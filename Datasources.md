# Datasources
You haven't add documents into index, DOCODO.NET retrieves documents from datasources. Each datasource implements _IIndexDataSource_ interface that has two methods: **Reset** - prepare datasource for enumerating and **Next** - get next document interface (IIndexDocument) or null if no any documents in datasource. Each datasource must have unique name.\ Datasource can also implement  _IIndexDirectDataSource_ interface that has indexer by filename and that returns IIndexDirectDocument interface. In this case will call it "direct datasource".

Direct datasource is used internally in Index class in order to store pages text and documents and quickly access it when generating search result. _Planned: You can construct Index<DirectDataSource> with different direct datasource._

Datasource's **Next** method returns IIndexDocument that inherits IEnumerable<IndexPage> and has additional **Name** property. IndexPage has **id** - unique identificator inside document and **text** - text content. Id value "0" is reserved for the first document's page that contains document headers in the form of _key=pair_ values separated by \n. 
 
## Base datasources

There are several base datasources and IndexDocuments implemented. 
- IndexPagedTextFile - IndexDocument that contains all pages in memory
- QueuedDataSource<<T>> - threadsafe datasource that has separate navigation task. Navigation starts when Reset method is called and fills internal ConcurrentQueue<<T>>. Callings to Next() method pops files from this queue. Base class for serveral datasources. QueuedDataSource<<T>> is abstract class. Deriving for this class one must override 
`protected override void Navigate(ConcurrentQueue<<T>> queue, CancellationToken token)`
in order to fill queue with items taking into account cancellation token and `IIndexDocument DocumentFromItem(T item)` that converts T class into IIndexDocument.
- IndexTextCacheDataSource - direct datasource that stores all texts in Zip archive
- DBDataSourceBase - base class for database datasources, inherits QueuedDataSource<<IIndexDocument>>. It has several AddRecord methods that helps to manage data from database. DBDataSourceBase declarates enum IndexType { File, Blob, Text } that defines how documents are stored in database: in filenames relative to some basepath, in blobs or in large text fields. 

## Included datasources

### DocumentsDataSource 
DocumentsDataSource datasource can be used to index all supported documents (PDF, HTML, TXT) in special path.
Usage:\
`new DocumentsDataSource(name,path);`\
where name - is unique name, path - starting path to documents (all subpaths are included)

### WebDataSource
WebDataSource can index html, text or pdf content using http protocol like web crawler.\
Usage:\
`new WebDataSource(name,url,indextypes)`\
where name - unique name of datasource, url is the starting path (parsed urls cannot go outside this path), indextypes is Regex filter for urls (if empty each url fitted).
 
### EntityDataSource<<T>>
EntityDataSource<<T>> represents indexing of IEnumerable<<T>> or IQueryable<<T>> entity. It can be used this any database.
Constructor:\
`EntityDataSource(string name, IEnumerable<T> entities, Func<T,string> filenameFunc, Func<T,object> selectKey)`\
where name - unique name of datasource, entities - enumerable entities, filenameFunc - delegate to extract filename from each entity, selectKey - delegate for selecting document's unique name from entity (object then converted to string).

### MySqlDBDocSource
Datasource for indexing MySQL database using MySql.Data.MySqlClient

## Custon datasources

You can inherit your own datasource from one of stanards or base datsources.

