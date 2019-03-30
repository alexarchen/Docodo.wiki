# class Index
Main class of DOCODO.NET library, performs both indexing and searching. You must create instance of this class to start working with DOCODO.NET library

## Constructor
    Index (string path=".", bool InMemory=false, Vocab []vocs=null)
  * **path** - working folder, if set it will load autmatically, else set WorkPath before call to Load or Create method else current folder will be used
  * **InMemory** - if true - load index into RAM, else use index from disk
  * **vocs** - vocabs to use with index, see 
[Vocabularies](https://github.com/alexarchen/Docodo/wiki/Vocabularies)

## Public Methods
 
**void AddDataSource(IIndexDataSource source)**\
Add datasource to index. Index can process documents from several datasource. For each datasource separate task is created. Read [Datasources](https://github.com/alexarchen/Docodo/wiki/Datasources) for information.

**void AddStopWords(string [] words)**\
Add words to stop words list. Stop words are not taken into account in index.

**void AddVoc (Vocab voc)**\
Add vocabulary of class Vocab to the index. Vocabulary contains grouped words stemms in order to use morphology search. See [Vocabularies](https://github.com/alexarchen/Docodo/wiki/Vocabularies) for more details.

**void LoadStopWords(string filename)**\
Load stop words list file lines. Stop words are not taken into account in index. Basic stop words file can be found in the [stop.txt ](https://github.com/alexarchen/Docodo/blob/master/Dict/stop.txt) repository file

**Task Create()**\
Create index async and return Task. You can use Index.Cansel() method or Index.cancellatonToken to cancel this task before it finishes.

**SearchResult Search(string req, SearchOptions opt=null)**\
Perform full text search using search request **req**. Language of search request is similar to Google or Yandex.
- space separated words are treated as been morphology searched and combined by AND logic
- to search excact form of the word use "" (for example `"man"` doens't search "men")
- to search with OR logic use | operator, don't forget to enclose group of OR-combined words in (): `man (black|blue) hat`
You can also use Filter and Fields search.

### Search Filter
Each document in index has original **Name** taken from datasource. It depends of source and starts with "{source}:{name}", where {source} is the unique name of the datasource. For file- and url-based sources the {name} is filename, for database sources {name} is row key value. You can add -filter:<<filter1>>,<<filter2>>... text into request to apply OR combined regular expression filters to the document name. <<filterx>>  is  regular expression processed by .NET System.Text.RegularExpressions library.

### Fields search
Each document in index has a set of field-value pairs taken from datasource. For database datasource it is a set of the fields from SQL request. Document {name} is also one of the fields. There is also {source} field. You can perform full-text search by fields using {field=expr} expression in any place of search request. For example: `man hat {author=charles (dickens|burton)}`\
You can also send only fields request in order to receive filtered documents, for example 
`{name=45} {author=charles (dickens|burton)}`. 

### Search result
Search method returns SearchResult class instance that contains set of found documents (ResultDocument) in **foundDocs** and list of found pages (ResultDocPage) in **foundPages**. Each found document contains corresponging found pages in **pages** property.
- **Succsess** indicates if request has been successfuly processed (even if no f=document has been found)
- **Error** contains error string if any or empty string
- **WordInfo **contains information about each word from request
#### ResultDocument
- **pages** - set of found pages (ResultDocPage) in this document
- **headers **- dictionary of document headers (such as name)
- **rank** - search rank of document, the greater values the more document corresponds to request
-  **summary**- string containing text fragments of most appropriate pages 
#### ResultDocPage
- **id **- id of page (often it is 1-based page number, 0 - for header page)
- **rank **- search rank of page, the greater values the more page corresponds to reques
- **pos **- list of found words position (in chars) starting from beginning of the page
- **text** - page text
Note, that found words in text fields and properties of search result related classes (ResultDocPage.summary, ResultDocPage.text, ResultDocument.headers) are enclosed in special symbols SearchResult.BEGIN_MATCHED_SYMBOL (ˋ) and SearchResult.END_MATCHED_SYMBOL (ˊ). You can simply highlight found words using Regex, for example for html output:
    Regex.Replace(s, @"ˋ(\w+)ˊ", "<b>${1}</b>")

