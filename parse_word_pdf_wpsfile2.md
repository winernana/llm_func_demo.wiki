_**splitter.py**_

## Sentence Window splitting strategy, ref:
#  https://github.com/milvus-io/bootcamp/blob/master/bootcamp/RAG/advanced_rag/sentence_window_with_langchain.ipynb

from typing import List

from langchain_core.documents import Document
from langchain_text_splitters import RecursiveCharacterTextSplitter


class Chunk:
    """
    Represents a chunk of text with associated metadata and embedding.

    A chunk is a segment of text extracted from a document, along with its reference
    information, metadata, and optional embedding vector.

    Attributes:
        text: The text content of the chunk.
        reference: A reference to the source of the chunk (e.g., file path, URL).
        metadata: Additional metadata associated with the chunk.
        embedding: The vector embedding of the chunk, if available.
    """

    def __init__(
        self,
        text: str,
        reference: str,
        metadata: dict = None,
        embedding: List[float] = None,
    ):
        """
        Initialize a Chunk object.

        Args:
            text: The text content of the chunk.
            reference: A reference to the source of the chunk.
            metadata: Additional metadata associated with the chunk. Defaults to an empty dict.
            embedding: The vector embedding of the chunk. Defaults to None.
        """
        self.text = text
        self.reference = reference
        self.metadata = metadata or {}
        self.embedding = embedding or None


def _sentence_window_split(
    split_docs: List[Document], original_document: Document, offset: int = 200
) -> List[Chunk]:
    """
    Create chunks with context windows from split documents.

    This function takes documents that have been split into smaller pieces and
    adds context from the original document by including text before and after
    each split piece, up to the specified offset.

    Args:
        split_docs: List of documents that have been split.
        original_document: The original document before splitting.
        offset: Number of characters to include before and after each split piece.

    Returns:
        A list of Chunk objects with context windows.
    """
    chunks = []
    original_text = original_document.page_content
    for doc in split_docs:
        doc_text = doc.page_content
        start_index = original_text.index(doc_text)
        end_index = start_index + len(doc_text) - 1
        wider_text = original_text[
            max(0, start_index - offset) : min(len(original_text), end_index + offset)
        ]
        reference = doc.metadata.pop("reference", "")
        doc.metadata["wider_text"] = wider_text
        chunk = Chunk(text=doc_text, reference=reference, metadata=doc.metadata)
        chunks.append(chunk)
    return chunks


def split_docs_to_chunks(
    documents: List[Document], chunk_size: int = 1500, chunk_overlap=100
) -> List[Chunk]:
    """
    Split documents into chunks with context windows.

    This function splits a list of documents into smaller chunks with overlapping text,
    and adds context windows to each chunk by including text before and after the chunk.

    Args:
        documents: List of documents to split.
        chunk_size: Size of each chunk in characters.
        chunk_overlap: Number of characters to overlap between chunks.

    Returns:
        A list of Chunk objects with context windows.
    """
    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=chunk_size, chunk_overlap=chunk_overlap
    )
    all_chunks = []
    for doc in documents:
        split_docs = text_splitter.split_documents([doc])
        split_chunks = _sentence_window_split(split_docs, doc, offset=300)
        all_chunks.extend(split_chunks)
    return all_chunks   

_**word_all_process.py**_   

## Sentence Window splitting strategy, ref:
#  https://github.com/milvus-io/bootcamp/blob/master/bootcamp/RAG/advanced_rag/sentence_window_with_langchain.ipynb

from typing import List

from langchain_core.documents import Document
from langchain_text_splitters import RecursiveCharacterTextSplitter


class Chunk:
    """
    Represents a chunk of text with associated metadata and embedding.

    A chunk is a segment of text extracted from a document, along with its reference
    information, metadata, and optional embedding vector.

    Attributes:
        text: The text content of the chunk.
        reference: A reference to the source of the chunk (e.g., file path, URL).
        metadata: Additional metadata associated with the chunk.
        embedding: The vector embedding of the chunk, if available.
    """

    def __init__(
        self,
        text: str,
        reference: str,
        metadata: dict = None,
        embedding: List[float] = None,
    ):
        """
        Initialize a Chunk object.

        Args:
            text: The text content of the chunk.
            reference: A reference to the source of the chunk.
            metadata: Additional metadata associated with the chunk. Defaults to an empty dict.
            embedding: The vector embedding of the chunk. Defaults to None.
        """
        self.text = text
        self.reference = reference
        self.metadata = metadata or {}
        self.embedding = embedding or None


def _sentence_window_split(
    split_docs: List[Document], original_document: Document, offset: int = 200
) -> List[Chunk]:
    """
    Create chunks with context windows from split documents.

    This function takes documents that have been split into smaller pieces and
    adds context from the original document by including text before and after
    each split piece, up to the specified offset.

    Args:
        split_docs: List of documents that have been split.
        original_document: The original document before splitting.
        offset: Number of characters to include before and after each split piece.

    Returns:
        A list of Chunk objects with context windows.
    """
    chunks = []
    original_text = original_document.page_content
    for doc in split_docs:
        doc_text = doc.page_content
        start_index = original_text.index(doc_text)
        end_index = start_index + len(doc_text) - 1
        wider_text = original_text[
            max(0, start_index - offset) : min(len(original_text), end_index + offset)
        ]
        reference = doc.metadata.pop("reference", "")
        doc.metadata["wider_text"] = wider_text
        chunk = Chunk(text=doc_text, reference=reference, metadata=doc.metadata)
        chunks.append(chunk)
    return chunks


def split_docs_to_chunks(
    documents: List[Document], chunk_size: int = 1500, chunk_overlap=100
) -> List[Chunk]:
    """
    Split documents into chunks with context windows.

    This function splits a list of documents into smaller chunks with overlapping text,
    and adds context windows to each chunk by including text before and after the chunk.

    Args:
        documents: List of documents to split.
        chunk_size: Size of each chunk in characters.
        chunk_overlap: Number of characters to overlap between chunks.

    Returns:
        A list of Chunk objects with context windows.
    """
    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=chunk_size, chunk_overlap=chunk_overlap
    )
    all_chunks = []
    for doc in documents:
        split_docs = text_splitter.split_documents([doc])
        split_chunks = _sentence_window_split(split_docs, doc, offset=300)
        all_chunks.extend(split_chunks)
    return all_chunks   

_**prompt 从文本中提取题目**_   
prompt = '''你是一个专业金融类考试试题提取员。\n以上这段文字直接截取至金融类相关的考试试卷,因此存在不相关文字乱入及信息截断问题。基于文字中的内容，识别其中包含的考题信息，并判断包含的考题信息是够完整。如果题干不全、选项不全、没有答案或答案不全，则认为考题信息不完整。针对考题信息完整的考题，依据所给考题的题干、答案及评分标准生成对应json格式的数据。如果考题不完整，则直接跳过该题不进行输出。一个完整考题生成一个json格式的字典：{"instruct":"**", "question":"**", "answer":["**",...], "category":"**"}。\n category为考题类别,数据类型为字符串,且必须从【判断题,选择题,主观题】中进行选择,选择题包括单选题和多选题。判断题为对错判断,通过A、B分别表示对错进行选择的,也是判断题。其他类型的题目为主观题。\n instruct为考题的依据的参考材料,数据类型为字符串。instruct通常在主观题中才回存在。如果为客观题,instruct设置为空字符串。一段参考材料存在多个问题时，每个问题生成一个json字典,同时每个json字典中instruct字段复用相同的参考材料。\n question为考题的题干,数据类型为字符串。如果考题类型属于选择题或者带选项的判断题,question中必须包含完整的选项。\n answer为考题的答案,为一个list,其中每个元素为一个字符串。如果是单选题,answer只需包含一个代表正确答案选项的字符,比如["A"]。如果是判断题,必须从【对,错】中进行选择。如果判断题以A、B选择方式给出,则识别对应A、B多代表的含义将对或错填入。如果是多选题,answer需要包含所有代表正确答案选项的字符,比如["A", "C","D"]。如果是主观题且答案包含多条对应的得分点,则answer中每个元素为对应得分点的文本,有多少个得分点则包含多少个元素。如果是主观题且答案没有区分得分点,则answer只需要一个包含对应答案文本的元素。得分点必须是原始题目中有明确的说明,不要自行切分文本形成多个得分点。\n score为对应answer的得分,为一个list且元素数量与answer保持一致,其中每个元素为一个float型浮点数。对应数值只在题目为主观题且包含多个得分点时有效,其他情况对应数值统一设置为1。每个得分点的分数必须来自原始答案的文本信息。如果答案文字中没有提供对应得分点的分数,则每个得分点的分数统一设为1。\n 最终返回一个包含上述json格式的list。如果有多道考题，则返回一个包含多个json 元素的list。如果没有包含完整考题，则返回空list。\n\n 样例一：输入：\n 分行如办理NRA贸易融资业务，需自行创设制度并完成分行发文。（B) \n A.对 \n B.错 \n 2、我行可基于国内信用证质押，为客户核准国际贸易融资综合授信。（B) \n A. \n\n 输出：\n [{"instruct": "", "question":"分行如办理NRA贸易融资业务，需自行创设制度并完成分行发文。\n A.对 \n B.错", "answer":["错"], "score":[1], "category":"判断题"}] \n\n 样例二: \n 输入:\n 4、下列属于新型离岸国际贸易范畴的是 （ABCD） \n A.离岸转手买卖 \n B.委托境外加工 \n C.全球采购 \n D.境外工程第三国采购 \n\n 5、出口闪贷纳入以下哪些普惠金融考核指标： （ABCD）\n A.普惠贷款增量 \nB.普惠客户数 \nC.小微企业 \n\n 输出: \n[{"instruct":"", "question":"下列属于新型离岸国际贸易范畴的是 （ABCD） \n A.离岸转手买卖 \n B.委托境外加工 \n C.全球采购 \n D.境外工程第三国采购", "answer":["A","B","C","D"], "score":[1, 1, 1, 1], "category":"选择题"}] \n\n样例三:\n输入:\n融资,分行选择哪两类方案,不会影响全行"90天以上贸易融资比重"指标?\n1、办理进口T/T押汇(2分)\n2、办理进口代付，代付行为境内银行（2分）45554\n简答题二（13分）\n 国际'''

