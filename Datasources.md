# Datasources
You haven't add documents into index, DOCODO.NET retrieves documents from datasources. Each datasource implements _IIndexDataSource_ interface that has two methods: **Reset** - prepare datasource for enumerating and **Next** - get next document interface (IIndexDocument) or null if no any documents in datasource. Datasource can also implement  _IIndexDirectDataSource_ interface that has indexer by filename and that returns IIndexDirectDocument interface. In this case will call it "direct datasource".

Direct datasource is used internally in Index class in order to store pages text and documents and quickly access it when generating search result. _Planned: You can construct Index<DirectDataSource> with different direct datasource._


 

