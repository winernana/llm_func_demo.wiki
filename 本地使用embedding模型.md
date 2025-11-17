chromadb_apply_demo1.py   
"""
import chromadb
from chromadb.config import Settings
from sentence_transformers import SentenceTransformer
import pdfplumber
import pytesseract
from PIL import Image
import io
import os
import requests

# 1. 加载自定义嵌入模型
class CustomEmbeddingModel:
    def __init__(self, model_name='BAAI/bge-small-zh-v1.5'):
        self.model = SentenceTransformer(model_name)

    def encode(self, texts):
        """将文本转换为嵌入向量"""
        return self.model.encode(texts)

# 2. 读取 PDF 文件并提取文本和表格
def extract_text_and_tables(pdf_path):
    """
    提取 PDF 中的文本和表格
    """
    text = ""
    tables = []

    with pdfplumber.open(pdf_path) as pdf:
        for page_num, page in enumerate(pdf.pages):
            print(f"正在处理第 {page_num + 1} 页...")

            # 提取文本
            page_text = page.extract_text()
            if page_text:
                text += page_text + "\n"

            # 提取表格
            page_tables = page.extract_tables()
            for table in page_tables:
                tables.append(table)

    return text, tables

# 3. 处理表格数据
def process_tables(tables):
    """
    将表格数据转换为结构化文本
    """
    table_texts = []
    for table in tables:
        table_text = "表格内容:\n"
        for row in table:
            table_text += " | ".join(str(cell) for cell in row) + "\n"
        table_texts.append(table_text)
    return table_texts

# 4. 处理图片和 OCR
def extract_text_from_images(pdf_path):
    """
    提取 PDF 中的图片并执行 OCR
    """
    text = ""
    try:
        import fitz  # PyMuPDF
        doc = fitz.open(pdf_path)
        for page_num in range(len(doc)):
            print(f"正在提取第 {page_num + 1} 页的图片文本...")
            page = doc.load_page(page_num)
            image_list = page.get_images(full=True)
            for img_index, img in enumerate(image_list):
                xref = img[0]
                base_image = doc.extract_image(xref)
                image_bytes = base_image["image"]
                image = Image.open(io.BytesIO(image_bytes))
                ocr_text = pytesseract.image_to_string(image, lang='chi_sim')  # 中文 OCR
                text += ocr_text + "\n"
    except ImportError:
        print("未安装 PyMuPDF，跳过图片 OCR 提取。")
    return text

# 5. 将文本分割为段落或句子
def split_text(text, chunk_size=500):
    """
    将文本分割为固定大小的段落
    """
    chunks = [text[i:i + chunk_size] for i in range(0, len(text), chunk_size)]
    return chunks

# 6. 将文本向量化并存储到 ChromaDB
def store_embeddings_in_chromadb(text_chunks, embedding_model, collection_name="pdf_documents"):
    """
    将文本向量化并存储到 ChromaDB
    """
    # 初始化 ChromaDB 客户端，禁用匿名遥测
    client = chromadb.Client(settings=Settings(
        chroma_db_impl="duckdb+parquet",
        persist_directory=".chromadb/",  # 数据存储目录
        anonymized_telemetry=False  # 禁用匿名遥测
    ))

    # 创建或加载集合
    collection = client.get_or_create_collection(name=collection_name)

    # 生成嵌入向量
    print("正在生成嵌入向量...")
    embeddings = embedding_model.encode(text_chunks)

    # 将文本和嵌入向量存储到 ChromaDB
    print("正在存储嵌入向量到 ChromaDB...")
    for idx, (chunk, embedding) in enumerate(zip(text_chunks, embeddings)):
        collection.add(
            documents=[chunk],  # 文本内容
            embeddings=[embedding.tolist()],  # 嵌入向量
            ids=[str(idx)]  # 唯一 ID
        )

    # 持久化保存数据
    client.persist()
    print(f"存储完成，共存储 {len(text_chunks)} 个段落。")

# 7. 使用 DeepSeek API 进行问答
class DeepSeekAPI:
    def __init__(self, api_key):
        self.api_key = api_key
        self.base_url = "https://api.deepseek.com/v1/chat/completions"  # 替换为实际 API 地址

    def query(self, prompt, context):
        """
        调用 DeepSeek API 进行问答
        """
        headers = {
            "Authorization": f"Bearer {self.api_key}",
            "Content-Type": "application/json"
        }
        data = {
            "model": "deepseek-chat",  # 替换为实际模型名称
            "messages": [
                {"role": "system", "content": "你是一个有用的助手。"},
                {"role": "user", "content": f"{context}\n\n问题: {prompt}"}
            ]
        }
        response = requests.post(self.base_url, headers=headers, json=data)
        if response.status_code == 200:
            return response.json()["choices"][0]["message"]["content"]
        else:
            raise Exception(f"DeepSeek API 请求失败: {response.status_code}, {response.text}")

# 8. 主函数
def main():
    # 读取本地 PDF 文件
    pdf_path = "path_to_your_pdf_file.pdf"  # 替换为你的 PDF 文件路径
    if not os.path.exists(pdf_path):
        raise FileNotFoundError(f"文件 {pdf_path} 不存在")

    # 初始化自定义嵌入模型
    embedding_model = CustomEmbeddingModel()

    # 提取文本和表格
    print("开始提取文本和表格...")
    text, tables = extract_text_and_tables(pdf_path)
    print("PDF 文本和表格提取完成。")

    # 处理表格数据
    print("正在处理表格数据...")
    table_texts = process_tables(tables)
    text += "\n".join(table_texts)
    print("表格数据处理完成。")

    # 提取图片中的文本（OCR）
    print("正在提取图片文本...")
    ocr_text = extract_text_from_images(pdf_path)
    text += ocr_text
    print("图片 OCR 提取完成。")

    # 分割文本
    print("正在分割文本...")
    text_chunks = split_text(text)
    print(f"文本分割完成，共 {len(text_chunks)} 个段落。")

    # 向量化并存储到 ChromaDB
    store_embeddings_in_chromadb(text_chunks, embedding_model)

    # 初始化 DeepSeek API
    deepseek_api = DeepSeekAPI(api_key="your_deepseek_api_key")  # 替换为你的 DeepSeek API Key

    # 示例问答
    while True:
        question = input("请输入你的问题（输入 'exit' 退出）：")
        if question.lower() == "exit":
            break

        # 从 ChromaDB 中检索最相关的段落
        client = chromadb.Client(settings=Settings(
            chroma_db_impl="duckdb+parquet",
            persist_directory=".chromadb/",
            anonymized_telemetry=False
        ))
        collection = client.get_collection(name="pdf_documents")
        question_embedding = embedding_model.encode([question])
        results = collection.query(
            query_embeddings=[question_embedding[0].tolist()],
            n_results=3  # 返回最相关的 3 个段落
        )

        # 将检索到的段落作为上下文
        context = "\n".join(results["documents"][0])

        # 调用 DeepSeek API 进行问答
        answer = deepseek_api.query(question, context)
        print(f"答案: {answer}")


if __name__ == "__main__":
    main()
"""

chromadb_apply_demo2.py   
"""
import chromadb
import torch
import requests
from transformers import RagTokenizer, RagRetriever, RagSequenceForGeneration, AutoModel, AutoTokenizer
from chromadb import Client, Settings


# 2. 加载 BGE-small-zh-v1.5 嵌入模型
bge_model_name = "/data/bge-small-zh-v1.5"  #本地模型路径
bge_tokenizer = AutoTokenizer.from_pretrained(bge_model_name)
bge_model = AutoModel.from_pretrained(bge_model_name)

# 3. 设置 ChromaDB 作为向量数据库
chroma_client = chromadb.Client(settings=Settings(anonymized_telemetry=False))
collection = chroma_client.get_or_create_collection(name="deepseek_collection")

# 4. 从本地读取文档并存储到 ChromaDB
def load_documents_from_local(file_path):
    with open(file_path, "r", encoding="utf-8") as file:
        documents = file.readlines()
    return [{"id": str(i), "text": doc.strip()} for i, doc in enumerate(documents)]

# 5. 定义文本嵌入函数
def get_embedding(text):
    inputs = bge_tokenizer(text, return_tensors="pt", padding=True, truncation=True)
    with torch.no_grad():
        outputs = bge_model(**inputs)
    return outputs.last_hidden_state.mean(dim=1).squeeze().numpy()

# 6. 将文档添加到 ChromaDB
def add_documents_to_chromadb(documents):
    embeddings = [get_embedding(doc["text"]) for doc in documents]
    collection.add(
        documents=[doc["text"] for doc in documents],
        ids=[doc["id"] for doc in documents],
        embeddings=embeddings
    )

# 7. 调用 DeepSeek 大模型 API
def call_deepseek_api(query, context):
    api_url = "https://api.deepseek.com/v1/chat/completions"  # 替换为实际的 DeepSeek API 地址
    headers = {
        "Content-Type": "application/json"
    }
    data = {
        "model": "deepseekv3",  # 替换为实际的模型名称
        "messages": [
            {"role": "system", "content": "你是一个助手，根据提供的上下文回答问题。"},
            {"role": "user", "content": f"上下文：{context}\n\n问题：{query}"}
        ],
        "stream": false
    }
    response = requests.post(api_url, headers=headers, json=data)
    if response.status_code == 200:
        return response.json()["choices"][0]["message"]["content"]
    else:
        raise Exception(f"DeepSeek API 调用失败: {response.status_code}, {response.text}")

# 8. 定义检索增强生成函数
def rag_chromadb_bge_deepseek(query):
    # 使用 BGE 模型计算查询的嵌入
    query_embedding = get_embedding(query)

    # 使用 ChromaDB 检索相关文档
    results = collection.query(
        query_embeddings=[query_embedding],
        n_results=2  # 检索前 2 个最相关的文档
    )
    retrieved_docs = results["documents"][0]
    context = "\n".join(retrieved_docs)

    # 调用 DeepSeek 大模型生成答案
    answer = call_deepseek_api(query, context)
    return answer

# 9. 主函数
def main():
    # 从本地读取文档
    file_path = "D:/bigmodel"  # 替换为你的本地文档路径
    documents = load_documents_from_local(file_path)

    # 将文档添加到 ChromaDB
    add_documents_to_chromadb(documents)

    # 验证脚本
    query = "DeepSeek 是什么？"
    answer = rag_chromadb_bge_deepseek(query)
    print(f"Query: {query}")
    print(f"Answer: {answer}")

if __name__ == "__main__":
    main()
"""