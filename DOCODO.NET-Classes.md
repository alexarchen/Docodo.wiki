# class Index
Main class of DOCODO.NET library, performs both indexing and searching. You must create instance of this class to start working width DOCODO.NET library

## Constructor
**Index (string path=".", bool InMemory=false, Vocab []vocs=null)**\
  **path** - working folder, if set it will load autmatically, else set WorkPath before call to Load or Create method\
  **InMemory** - if true load index into memory, else on use index from disk\       
  **vocs** - vocabs to use with index

## Public Methods
 
**void AddDataSource(IIndexDataSource source)**\
Add datasource to index. Index can process documents from several datasource. For each datasource separate task is created.

**void AddStopWords(string [] words)**\
Add words to stop words list. Stop words are not taken into account in index.

**void AddVoc (Vocab voc)**\
Add vocabulary of class Vocab to the index. Vocabulary contains grouped words stemms in order to use morphology search. See [Vocabularies](https://github.com/alexarchen/Docodo/wiki/Vocabularies) for more details.

**void LoadStopWords(string filename)**\
Load stop words list file lines. Stop words are not taken into account in index. Basic stop words file can be found in the [stop.txt ](https://github.com/alexarchen/Docodo/blob/master/Dict/stop.txt) repository file

**Task Create()**\
Create index async and return Task. You can use Index.Cansel() method or Index.cancellatonToken to cancel this task before it finishes.

**SearchResult Search(string req, SearchOptions opt=null)**\
Perform full text search using search request **req**. Language of search request is similar to Google or Yandex.\
- simply space separated words are treated as been morphology searched with AND logic\
- to search excact form of the word use "" (for example `"man"` doens't search "men")\
- to search with OR logic use | operator, don't forget to enclose group of OR-combined words in (): `man (black|blue) hat`\
You can also use Filter and Fields search.
### Search Filter
Each document in index has original **name** taken from datasource. It depends of source. For file- and url-based sources the name is filename, for database sources name is key value. You can add --filter:<filter1>,<filter2>... text into request to apply OR combined filters to the document name. <filter1>,.., is simple regular expression.

### Fields search
Each document in index has a set of field-value pair taken from datasource. For database datasource it is set of fields from SQL request. Document **name **is also one of the fields. You can perform full-text search by fields using {field=value} expression in search request. For example: `man hat {author=charles dickens}` 

### Search result
Search method returns SearchResult class instance that contains set of found documents in foundDocs and list of found pages in foundPages. Each focund document contains corresponging found pages in **pages** property.

