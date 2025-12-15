**parse_word_pdf_wpsfile1 和 parse_word_pdf_wpsfile2合并可用 **  

_**base.py**_

import os
from abc import ABC
from typing import List

from langchain_core.documents import Document


class BaseLoader(ABC):
    """
    Abstract base class for file loaders.

    This class defines the interface for loading documents from files and directories.
    All specific file loaders should inherit from this class and implement the required methods.
    """

    def __init__(self, **kwargs):
        """
        Initialize the loader with optional keyword arguments.

        Args:
            **kwargs: Optional keyword arguments for specific loader implementations.
        """
        pass

    def load_file(self, file_path: str) -> List[Document]:
        """
        Load a single file and convert it to Document objects.

        Args:
            file_path: Path to the file to be loaded.

        Returns:
            A list of Document objects containing the text and metadata.

        Note:
            Return a list of Document objects which contain the text and metadata.
            In the metadata, it's recommended to include the reference to the file.
            e.g. return [Document(page_content=..., metadata={"reference": file_path})]
        """
        pass

    def load_directory(self, directory: str) -> List[Document]:
        """
        Load all supported files from a directory.

        Args:
            directory: Path to the directory containing files to be loaded.

        Returns:
            A list of Document objects from all supported files in the directory.
        """
        documents = []
        for file in os.listdir(directory):
            for suffix in self.supported_file_types:
                if file.endswith(suffix):
                    documents.extend(self.load_file(os.path.join(directory, file)))
        return documents

    @property
    def supported_file_types(self) -> List[str]:
        """
        Get the list of file extensions supported by this loader.

        Returns:
            A list of supported file extensions (without the dot).
        """
        pass

-**multi_pdf_process.py**_  

import os
import json
import multiprocessing
import logging

from datetime import datetime
from tqdm import tqdm
from pdf_loader import PDFLoader
from splitter import split_docs_to_chunks
from mylog import Logger

log = Logger('./lwl-logs/SR-zhsw_parse_pdfs.log', logging.DEBUG, logging.DEBUG)


def save_strings_to_jsonl(strings, file_path):
    """
    将字符串列表保存到 JSONL 文件中，每个字符串作为一行。

    :param strings: 字符串列表
    :param file_path: 保存的 .jsonl 文件路径
    """
    with open(file_path, 'w', encoding='utf-8') as file:
        for string in strings:
            json_line = json.dumps({"text": string}, ensure_ascii=False)
            file.write(json_line + '\n')


def process_pdf(pdf_path_tuple):
    """
    处理单个 PDF 文件，将其转换为 JSONL 格式。

    :param pdf_path_tuple: (PDF 文件路径, JSONL 文件保存路径) 元组
    """
    pdf_path, save_path = pdf_path_tuple
    file_loader = PDFLoader()
    log.info("pdf_path:{}".format(pdf_path))
    if not os.path.exists(pdf_path):
        raise FileNotFoundError(f"Error: File '{pdf_path}' does not exist.")

    docs = file_loader.load_file(pdf_path)

    # 分割文档为 chunks
    chunks = split_docs_to_chunks(docs, chunk_size=3000, chunk_overlap=200)

    # 保存处理结果
    save_strings_to_jsonl([chunk.text for chunk in chunks], save_path)


def process_folder(input_folder, output_folder, num_workers=4):
    """
    递归遍历文件夹，处理其中的所有 PDF 文件，并在目标文件夹中创建相应 JSONL 文件。

    :param input_folder: 输入 PDF 文件所在的文件夹
    :param output_folder: 输出 JSONL 文件所在的文件夹
    :param num_workers: 并发进程数
    """
    if not os.path.exists(input_folder):
        raise FileNotFoundError(f"Error: Folder '{input_folder}' does not exist.")

    pdf_paths = []

    for root, _, files in os.walk(input_folder):
        for file in files:
            if file.lower().endswith(".pdf"):
                pdf_path = os.path.join(root, file)

                # 计算 JSONL 文件存储路径（保持相同文件结构）
                relative_path = os.path.relpath(pdf_path, input_folder)
                jsonl_path = os.path.join(output_folder, os.path.splitext(relative_path)[0] + ".jsonl")

                # 确保子文件夹结构一致
                os.makedirs(os.path.dirname(jsonl_path), exist_ok=True)

                pdf_paths.append((pdf_path, jsonl_path))

    # 使用多进程并行处理 PDF 文件
    with multiprocessing.Pool(num_workers) as pool:
        list(tqdm(pool.imap_unordered(process_pdf, pdf_paths), total=len(pdf_paths), desc="Processing PDFs"))


def main():
    start_time = datetime.now()
    log.info("parse_pdf start_time:{}".format(start_time))

    input_folder = r"/opt/pdf_datas/pdf_parse/pdfs_mv1/SR-注会实务（文件夹里自动更新）/"
    output_folder = r"/opt/pdf_datas/pdf_parse/pdfs_mv1_json/SR-zhsw_json/"

    process_folder(input_folder, output_folder, num_workers=4)
    end_time = datetime.now()
    log.info("parse_pdf end_time:{}".format(end_time))


if __name__ == "__main__":
    main()

_**pdf_loader.py**_

from typing import List

from langchain_core.documents import Document

from base import BaseLoader


class PDFLoader(BaseLoader):
    """
    Loader for PDF files.

    This loader handles PDF files and also supports text files with extensions like .txt and .md,
    converting them into Document objects for further processing.
    """

    def __init__(self):
        """
        Initialize the PDFLoader.
        """
        pass

    def load_file(self, file_path: str) -> List[Document]:
        """
        Load a PDF file and convert it to a Document object.

        Args:
            file_path: Path to the PDF file to be loaded.

        Returns:
            A list containing a single Document object with the file content and reference.

        Note:
            This loader also supports .txt and .md files for convenience.
        """
        import pdfplumber

        if file_path.endswith(".pdf"):
            with pdfplumber.open(file_path) as file:
                page_content = "\n\n".join([page.extract_text() for page in file.pages])
                return [Document(page_content=page_content, metadata={"reference": file_path})]
        elif file_path.endswith(".txt") or file_path.endswith(".md"):
            with open(file_path, "r", encoding="utf-8") as file:
                page_content = file.read()
                return [Document(page_content=page_content, metadata={"reference": file_path})]

    @property
    def supported_file_types(self) -> List[str]:
        """
        Get the list of file extensions supported by this loader.

        Returns:
            A list of supported file extensions: ["pdf", "md", "txt"].
        """
        return ["pdf", "md", "txt"]


_**pdf_process_lwl.py**_   


import os
import json
import threading

from tqdm import tqdm
from concurrent.futures import ThreadPoolExecutor
from pdf_loader import PDFLoader
from splitter import split_docs_to_chunks


def save_strings_to_jsonl(strings, file_path):
    """
    将字符串列表保存到 JSONL 文件中，每个字符串作为一行。
    
    :param strings: 字符串列表
    :param file_path: 保存的 .jsonl 文件路径
    """
    with open(file_path, 'w', encoding='utf-8') as file:
        for string in strings:
            # 构建 JSON 对象并写入文件
            json_line = json.dumps({"text": string}, ensure_ascii=False)
            file.write(json_line + '\n')
    return


def process_pdf(pdf_path, save_path):
    file_loader = PDFLoader()

    if isinstance(pdf_path, str):
        pdf_path = [pdf_path]
    all_docs = []
    for path in tqdm(pdf_path, desc="Loading files"):
        if not os.path.exists(path):
            raise FileNotFoundError(f"Error: File or directory '{path}' does not exist.")
        if os.path.isdir(path):
            docs = file_loader.load_directory(path)
        else:
            docs = file_loader.load_file(path)
        all_docs.extend(docs)
    # print("Splitting docs to chunks...")
    chunks = split_docs_to_chunks(
        all_docs,
        chunk_size=3000,
        chunk_overlap=200,
    )
    save_strings_to_jsonl([chunk.text for chunk in chunks], save_path)


def main2():
    process_pdf(
        # pdf_path=r"E:\deep-searcher\pdf-md\FRM二级经典题操作风险_Mikey_金程教育\auto\FRM二级经典题操作风险_Mikey_金程教育.md",
        # save_path=r"E:\deep-searcher\pdf-md\FRM二级经典题操作风险_Mikey_金程教育\auto\FRM二级经典题操作风险_Mikey_金程教育_md.jsonl"
        pdf_path = r"D:\my_folder\code_set\python_code\pdf_parse_demo\pdf_data\市场-百题集训-直播讲义.pdf",
        save_path = r"D:\my_folder\code_set\python_code\pdf_parse_demo\pdf_res\市场-百题集训-直播讲义.jsonl"
    )

def get_file_path():
    file_save_parh = []
    f_path = r"D:\my_folder\code_set\python_code\pdf_parse_demo\pdf_data"
    save_f = r"D:\my_folder\code_set\python_code\pdf_parse_demo\pdf_res"
    for root, dirs, files in os.walk(f_path):
        for file in files:
            file_path = os.path.join(root, file)
            save_path = os.path.join(save_f, file).replace(".pdf", ".jsonl")
            file_save_parh.append([file_path, save_path])
    return file_save_parh


def main():
    file_names = get_file_path()
    with ThreadPoolExecutor(max_workers=5) as executor:
        # 提交任务到线程池
        futures = [executor.submit(process_pdf, file_name[0], file_name[1]) for file_name in file_names]

        # 等待所有任务完成
        for future in futures:
            future.result()


if __name__ == "__main__":
    main()