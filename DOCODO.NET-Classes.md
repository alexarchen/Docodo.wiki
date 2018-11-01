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

**void LoadStopWords(string filename)**\
Load stop words list file lines. Stop words are not taken into account in index. Basic stop words file can be found in the [stop.txt ](https://github.com/alexarchen/Docodo/blob/master/Dict/stop.txt) repository file

**void AddVoc (Vocab voc) **\
Add vocabulary of class Vocab to the index. Vocabulary contains grouped words stemms in order to use morphology search. See [Vocabularies](https://github.com/alexarchen/Docodo/wiki/Vocabularies) for more details.

**Task Create()**\
Create index async and return Task. You can use Index.Cansel() method or Index.cancellatonToken to cancel this task before it finishes.

