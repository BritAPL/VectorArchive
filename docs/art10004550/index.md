---
vid: '10004550'
title: Exploring ActiveX Data Objects from Dyalog APL
authors:
- J. Korablev
- G. Roche
volume: '16'
issue: '4'
page: '116'
transcribed: from page images of VOL.16-NO.4-APRIL-2000.pdf, pages 118–129 (printed 116–127); Claude, 2026-12-29
review: draft
tags:
- system interfaces
- data and files
queries:
- The Contents and the index call this “Exploring ActiveX Data Objects from a Dyalog APL Point of View”; the title here is the one printed over the article.
- Two connection strings broken over two lines in print (pp.120, 122) are joined.
- 'Kept as printed: “explicity” (p.121); “UserID=sa” and “User ID=sa”, both spellings (pp.120–124); “(-1)” with a minus sign, not a high minus (pp.120, 124).'
status: transcribed
issue_tab: n4-april-2000
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 116](../16/4/VOL.16-NO.4-APRIL-2000.pdf#page=118)*
{ .transcribed }

by J. Korablev and G. Roche (Gunter.Roche@gmx.de)
{ .byline }

## Abstract

This paper presents a short overview of the ActiveX Data Objects (ADO) model and the main steps for application development in Dyalog APL. ADO was created by Microsoft in order to provide an easy-to-use application level interface to currently known data sources. This interface is based on the underlying system service OLE DB and is used in tools for rapid application development. ADO is easily accessible for users, because it is included with popular Microsoft products such as Internet Explorer 4.0, Internet Information Server 4.0 etc. ADO is also available for download from the Microsoft Web site (the OLE DB SDK, the Microsoft Data Access Components 2.0, and the Data Access SDK). The implementation of ADO in Dyalog APL is based upon OLE Automation, a mechanism that allows one application to control another, and which provides the ability to mix code written in different programming languages.

## Introduction

OLE DB and ADO are the low and high levels of interface that enable Universal Data Access. This is Microsoft strategy for providing access to all types of information from a variety of data sources (relational and non-relational data, mainframe ISAM/VSAM, hierarchical databases, emails and file system, text, graphical, and more). For each kind of the data source there is a specific service component, called a provider. An integral part of OLE DB is the OLE DB Provider for ODBC, which enables OLE DB to communicate with today’s popular ODBC drivers and data sources.

There is a definite difference between ADO and OLE DB from the developers’ point of view. OLE DB enables universal access to any data. ADO facilitates it for developers of programs. Since ADO is located on top of OLE DB, it has a low memory overhead, and a small disk footprint. ADO supports key features for building client/server and Web-based applications, including the following:

- Independently-created objects. This allows the programmer to create and work only with the objects that are required.
- Improved performance by updating all data on the server in a single update (Batch Updating).
- Support for stored procedures.
- Different cursor types.
- Automatic or manual parameters management for better performance and more control.

ADO is implemented as an OLE Automation Server and is accessed from Dyalog APL using the `OLEClient` object. Note that OLE is very dependent on the Visual Basic programming language and APL syntax is more restricted than Visual Basic. This discussion of the ADO object model aims to cover the main steps involved in application development with Dyalog APL.

## ADO Object Model

ADO consists of 7 objects as described in the following figure:

![Diagram of boxes joined by arrows: Connection, Command and Recordset linked to one another by two-way arrows; Connection points to Errors and Properties, Command to Parameters and Properties, Recordset to Fields and Properties, and Fields to Properties](figure1.jpg)

*Figure 1. ADO object model and the interaction between objects*

The **Connection** (drives a connection under a definite provider), **Command** (executes a command, such as a command text, stored procedure, command prepare etc.), and **Recordset** (a set of records returned by commands) objects are *top-level* objects that can be created and destroyed independently. They are registered in the Windows registry as ADODB.Connection, ADODB.Command, and ADODB.Recordset, respectively.

In addition to these three top-level objects, there are four other subsidiary objects, that exist only within the context of their parent objects, and cannot be created separately, namely **Parameter, Field, Error** and **Property.**

The **Parameter** (ADODB.Parameter in the Windows registry) object can be created independently of a **Command** object. In this case it must be included in a **Parameters** collection of a **Command** before it is used in a command. **Parameter** objects can be created from the **Parameters** collection too, where they are placed automatically as a result of a statement syntax setting in a **Command** object. Calling its **Execute** method assigns corresponding **Value** properties to all **Parameter** objects in the collection. It provides the facility to use bind variables in SQL expressions. The **Field** object provides structural information about a single column of data within a **Recordset**. The **Error** object supplies extended error information about an error condition generated by the provider. The **Property** object describes provider-defined characteristics of an ADO object.

Each of the **Error, Property, Parameter** and **Field** objects are accumulated in the corresponding collections: **Errors, Properties, Parameters,** and **Fields.** (A Collection is a special kind of object that contains a set of other objects; you can think of it as a vector of objects.)

There are two ways to access the properties and methods of ADO objects from Dyalog APL. If, when an instance of an ADO object is created as an OLEClient object, the ‘AutoBrowse’ property is set to 1 (the default), the methods and the properties of this object appear as functions and variables in the OLEClient namespace. In principle, with a few exceptions, a method corresponds to an APL function and a property corresponds to an APL variable. This is possible because ADO objects have a type-library file with type information, that includes the name of the methods and properties exported by the object, together with descriptions of the arguments to each method and descriptions of the data types of each property. An alternative, is to specify AutoBrowse as 0 when creating the OLEClient. This causes Dyalog APL to create an empty namespace whose methods are accessible using `3 ⎕NQ` and whose properties may be queried and set using `⎕WG`, `⎕WS`. This approach is faster, because APL does not have to read the object’s type-library for the information it needs to establish functions and variables corresponding to the object’s methods and properties. However, in practice it is much better/safer/more maintainable to leave AutoBrowse as 1.

## Basic ADO Application Steps

This section describes the general flow and the basic steps for developing ADO applications in Dyalog APL. Most such applications use some variation of the following steps:

- Connect to a data source by means of a **Connection** object. Optionally, begin an explicit or implicit transaction.
- Optionally, create a **Command** object to represent an SQL command with or without parameters.
- Optionally, if a parameterized command is involved, specify columns, tables, and values in the SQL command as variable parameters via the **Parameter** object.
- Execute the command. This can be carried out by the **Command, Connection,** or **Recordset** object.
- After executing, a result is returned in a storage object **Recordset.**
- Optionally, view, sort, filter, and navigate the data in a **Recordset.**
- Edit, add, delete the data in a **Recordset.** Work directly with columns or rows via the **Fields** collection and **Field** objects.
- If it is all right, update the data source with changes from the object **Recordset.**
- If a transaction was used, commit or rollback the changes made during the transaction. This is a function of the **Connection** object.
- Retrieve the providers’ information about each object via a **Properties** collection. Each collection contains a set of **Property** objects for a specific instance of an object.
- Retrieve the information about errors during connection (**Error** objects via **Errors** collection).

The interaction between the ADO objects (methods, properties and objects collections for object creation) was shown in Figure 1.

## Open a Connection

The first step in any application is the connection to the data source. The data source is described in a *connection string.* The parameters, specified in a connection string, may differ for each provider and data source.

The main way for ADO to open a connection is to call the **Connection.Open** method with connection string, user id, password, and connection scheme (if undefined -1) as parameters:

```apl
⍝ Create object 'ADODB.Connection'
 'C1'#.⎕WC'OLEClient' 'ADODB.Connection'
⍝ Open connection
 #.C1.Open'Provider=SQLOLEDB;UserID=sa;Password=;database=pubs' 'sa' ''(-1)
```

Another way is to invoke the shortcut method, **Recordset.Open,** to both open a connection and instantiate a command object in one operation:

```apl
⍝ Create object 'ADODB.Recordset'
 'R1'#.⎕WC'OLEClient' 'ADODB.Recordset'
⍝ Open a connection
 Con←'Provider=SQLOLEDB;User ID=sa;Password=;database=pubs'
 #.R1.Open 'select * from authors' Con 2 3 1
⍝ Create namespace for this connection from property
 'C1' #.⎕WC #.R1.ActiveConnection
⍝ Create namespace for a command object from property
 'Com1' #.⎕WC #.R1.ActiveCommand
```

Number 2 in Open means dynamic cursor without restrictions, 3 means optimistic lock type, 1 interprets the text string in the first parameter as an SQL-command.

Alternatively, it is possible to use the **Command** object:

```apl
⍝ Create object 'ADODB.Command'
 'Com1'#.⎕WC 'OLEClient' 'ADODB.Command'
⍝ Open a connection
 #.Com1.ActiveConnection←'Provider=SQLOLEDB;User ID=sa;Password=;database=pubs'
⍝ Create namespace for this connection from property
 '#.C1'#.⎕WC #.Com1.ActiveConnection
```

Methods for OLE objects require a set of parameters of which some (or even all) are optional. Typically, the values for missing parameters are supplied by defaults or are allocated instead from properties. For example, the Open method of the Recordset object takes up to five parameters that specify Source, ActiveConnection, CursorType, LockType and Options respectively. Each of these can be specified by an equivalent property and then omitted from the method call itself. For example, from Visual Basic for Applications (VBA):

```text
rstEmployees.CursorType = adOpenKeyset
rstEmployees.LockType = adLockOptimistic
rstEmployees.Open "employee", cnn1, , , adCmdTable
```

APL does not have any syntax to allow you to omit an element from the argument to a function. In Dyalog APL, this problem is circumvented by naming the appropriate parameters explicity. Only those parameters that follow missing ones need to be named. For example:

```apl
rstEmployees.CursorType←adOpenKeyset
rstEmployees.LockType←adLockOptimistic
rstEmployees.Open'employee' 'cnn1'('Options'adCmdTable)
```

## Create a Command

A query command, typically written in SQL, requires the data source to return a **Recordset** object, containing rows of requested information, or used to change data in the database. The following steps with the collections, methods, and properties of a **Command** object will do it:

- Define the executable text of the command (for example, an SQL statement) in the **CommandText** property.
- Define parameterized queries or a stored procedure. In the command, ‘?’ placeholder substrings are replaced with parameters when a command is executed. This is possible only with the Command object.
- Specify the type of command in the **CommandType** property.
- Control whether or not the provider saves a compiled version of the command in the **Prepared** property to optimize performance.

    ```apl
    #.Com1.CommandText←'select * from authors where state=?'
    #.Com1.CommandType←1
    #.Com1.Prepared←1
    ```

Depending on the functionality of the data provider, some **Command** collections, methods, or properties may generate an error when referenced.

## Execute the Command

There are three methods that return a **Recordset: Connection.Execute, Command.Execute,** and **Recordset.Open.**

These methods are optimized to provide the benefits of each object:

- Both **Execute** methods return fast but read-only, forward-only **Recordset** objects.

    ```apl
     '#.R1'#.C1.Execute 'select * from authors' 1 1     ⍝ Connection object
    ⍝ Command object without parameters
     #.Com1.CommandText←'select * from authors where state=''CA'''
     '#.R1'#.Com1.Execute 1 '' 1
    ```

    The second parameter of the connection object method and the first parameter of the command object method is meaningless in Dyalog APL (any number). Both of the last parameters specify command text interpretation.

- The **Command.Execute** method allows the use of parameterized commands that can be invoked repeatedly.

    ```apl
    ⍝ Command object with parameters
     #.Com1.CommandText←'select * from authors where state=?'
     '#.R1'#.Com1.Execute ('CA') 1
    ```

- As mentioned above in the example of creating a connection, the **Open** method allows you to define the strategy and object used to access the data in the **CursorType** parameter; and the degree of isolation from other users, and whether the cursor should support updates in immediate or batch modes in the **LockType** parameter.

## Manipulate the Data

In ADO almost all processing of data is performed using **Recordset** objects. All **Recordset** objects consist of records (rows) and fields (columns) and are used to manipulate data from a provider:

1. Use **MoveFirst, MoveLast, MoveNext,** and **MovePrevious** methods, as well as the **Move** method, and **Filter** properties to navigate the data. Forward-only **Recordset** objects support only the **MoveNext** method.
2. Examine the position in the data set by means of the **BOF** and **EOF** properties for a begin and end of file during processing, the edit mode via the property **EditMode,** the state of the object with **State** property.
3. Fetch the data using the **GetRows** method.
4. Edit the data directly in the fields of the current record: insert using the **AddNew** method, update using the **Update** methods, delete via the **Delete** method. If a provider supports batch updating, more than one record can be transmitted in a single call to the database by means of the **UpdateBatch** method.

```apl
 'R1'#.⎕WC'OLEClient' 'ADODB.Recordset'
⍝ Connect to OLEDB Provider for ODBC and open the Recordset object
 C←'Provider=MSDASQL;UserID=sa;Password=;Data Source=LocalServer;database=proba'
 #.R1.Open 'select * from table' C 2 3 1
⍝ Fetch 5 records in the variable 'Table'
 #.Table←#.R1.GetRows 5
⍝ Return to first record
 #.R1.MoveFirst
 '#.R1.Flds'#.⎕WC #.R1.Fields         ⍝ Create fields collection
 '#.R1.Flds.Fld1'#.R1.Flds.Item 0     ⍝ Create 1. Field object
 '#.R1.Flds.Fld2'#.R1.Flds.Item 1     ⍝ Create 2. Field object
 '#.R1.Flds.Fld3'#.R1.Flds.Item 2     ⍝ Create 3. Field object
 #.R1.AddNew ⍬                        ⍝ Switch on insert mode
 #.R1.Flds.Fld1.Value←6               ⍝ Set value of 1.field
 #.R1.Flds.Fld2.Value←'description'   ⍝ Set value of 2.field
⍝ Insert large data by means of AppendChunk method of Field object
 #.R1.Flds.Fld3.AppendChunk 'First part of long data. '
 #.R1.Flds.Fld3.AppendChunk 'Second part of long data.'
 #.R1.Update ⍬                        ⍝ Update database
```

## Control the Transactions

When a set of changes that were made to the data source must be saved or cancelled as a single unit, the following transaction methods of the Connection object are employed:

- **BeginTrans** begins a new transaction;
- **CommitTrans** saves any changes and ends the current transaction;
- **RollbackTrans** cancels any changes made during the current transaction and ends the transaction.

In the above code `#.C1.BeginTrans` can be included, for example, after `#.R1.MoveFirst` and `#.C1.CommitTrans` or `#.C1.RollbackTrans` after `#.R1.Update ⍬`.

If a provider supports it, the transaction can also be controlled using the Execute method of the **Connection** object or **Command** object, with command text for the begin, commit and rollback transaction (for example, 'BEGIN TRAN', 'COMMIT TRAN', 'ROLLBACK TRAN' of TransactSQL of MS SQL Server).

Not all providers support transactions. The sign that the provider supports transactions is the provider-defined property “Transaction DDL”, appearing in the **Connection** object’s **Properties** collection. If the provider does not support transactions, calling one of these methods will return an error.

## Retrieve the Information from Collections

The main information about the **Property, Parameter,** and **Field** objects (from the corresponding collections **Properties, Parameters,** and **Fields)** can be retrieved using the **Name** and **Value** properties. **Name** provides the name of an object as a string value, **Value** indicates the value assigned to a **Property, Parameter,** or **Field** object and has the Variant data type. Only **Name** and **Value** properties are uniform for these objects. Other properties are mainly different.

Any operation on the database involving ADO objects can generate one or more data provider warnings and errors. As each error or warning occurs, one or more **Error** objects are placed in the **Errors** collection of the **Connection** object.

An **Error** object’s properties can be retrieved in order to obtain specific details about each error or warning, including the following:

- The **Description** property, which describes the situation in detail.
- The **Number** property, which contains unique identification of an error or a warning.
- The **Source** property, which identifies the origin of a problem.
- The **SQLState** is a five-character code for any problem encountered during the processing of an SQL statement.
- **NativeError** properties, which describe the provider-specific error or warning code.

The procedure with all these objects is similar:

```apl
 'C1'#.⎕WC'OLEClient' 'ADODB.Connection'
⍝ Open connection
 #.C1.Open'Provider=SQLOLEDB;UserID=sa;Password=;database=pubs' 'sa' ''(-1)
 '#.C1.Errs'#.⎕WC #.C1.Errors         ⍝ Create errors collection
 '#.C1.Errs.Err1'#.C1.Errs.Item 0     ⍝ Create 1. Error object
 DISPLAY #.C1.Errs.Err1.Number        ⍝ Show error number
 DISPLAY #.C1.Errs.Err1.Description   ⍝ Show error description
 #.C1.Errs.Clear              ⍝ Remove all of the objects from a collection
```

The property **Item** of the Errors collection (and of other collections too) takes a parameter (an index) and returns an object, so it actually behaves more like a method.

## Comparison between Different Approaches to Data Access

Dyalog APL can choose from many of Microsoft’s technologies for accessing data sources. These include:

- Open Database Connectivity (ODBC) for relational data via the ODBC API code.
- Remote Data Objects (RDO) for ODBC data.
- Data Access Objects (DAO) for local data (Microsoft Jet database engine).
- DAO for ODBC data (ODBCDirect).
- Microsoft ActiveX Data Objects (ADO) for all types of data.

All the above-mentioned object models (RDO, DAO, ODBCDirect, ADO) were invented to give developers the ability to avoid direct programming of the corresponding API. They are an artificial layer over this API, and provide all their functionality in an object model of type ‘easy-to-use’, rather than in a collection of function calls in a DLL.

Today, there are features that are not available in ADO, but which are present in one of the alternative object technologies. However, the aim of ADO is to become a superset of DAO and RDO.

One of ADO’s benefits here is the declaration of a simple and understandable language for accessing data. ADO now plays the role of the standard data access language for Microsoft tools and program products. For example, the current versions of Internet Information Server, Internet Explorer, Visual Basic, Visual C++, and Visual J++ can use ADO as their primary data access and control language. The next release of Microsoft Office promises to do this too.

A list of the major features found in ADO, DAO, RDO or ODBC API applications, is presented in the following table.

## ADO, DAO, RDO and ODBC API Feature Comparison

| Feature | ODBC API | ADO 2.0 | DAO 3.5 | RDO 2.0 |
|:--|:-:|:-:|:-:|:-:|
| Type of data source | ODBC | Any | Microsoft Jet, ISAM, ODBC | ODBC |
| Level of programming | Low | High | High | High |
| Asynchronous connection | N | Y | N | Y |
| Asynchronous running queries | N | Y | Y | Y |
| Disconnected Recordsets | N | Y | N | Y |
| Persistent Recordsets | N | Y | N | N |
| Events | N | Y | N | Y |
| Distributed transactions | Y | Y | N | Y |
| Free-Threaded | N | Y | N | N |
| Independently-created objects | N | Y | Y | Y |
| Queries as methods | N | Y | N | Y |
| Microsoft Jet Database Access | Y | Y | Y | N |

The use of ADO from Dyalog APL compared with the base ODBC API DLL shows on the one hand a little more general performance of the DLL-approach, because of the usual benefit of compiled DLLs vs. interpreted Dyalog APL. On the other hand, the performance of the base function calls in the DLL compared to the speed of the methods in ADO for connecting, query preparing, executing, fetching and closing is practically equal. Finally, ADO is more universal than the DLLs in offering functions, data types, and data sources. Additionally, ADO provides full control of all steps for data access in Dyalog APL.

The small differences in performance can be mitigated by optimal organisation of the program structure .

## Conclusions

ADO provides the capability to carry out query and manipulation (SELECT, INSERT, UPDATE, and DELETE statements) of all types of data. To access most popular relational data ADO can use OLE DB directly, or it can use the OLE DB Provider for ODBC. To access other types of data, there are other kinds of data providers.

Not all ADO features were discussed here, for example:

- **Free threading,** that allows one to build very powerful and scalable Web server applications.
- **Asynchronous queries,** that return control to the application before the query is completed.
- **Remote Recordsets,** that allow one to retrieve and manipulate data remotely, then update the source.
- Events, that allow ADO 2.0 to expose a list of events that can be used to control all aspects of the connection, query, and table access process.

Since ADO is a COM-based component, called using the Automation interface, Dyalog APL can use ADO and combine high-performance access to any data source with its own capabilities of efficient array data processing.

## References

1. Microsoft, *OLE DB 2.0 Programmer’s Reference and Data Access SDK,* Microsoft Press, 1998.
2. Dyalog APL for Windows, *Interface Guide,* Dyadic Systems Ltd., 1999.
