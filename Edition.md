# Edition

## 1. Creating a new Edition on Open Library

Creates this book as an Edition associated with the work having olid work_olid

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> = ol.Edition.create(Book(...), u'OL2514725W')
```

## 2. JSON to Book Object

Creates a Book Object using the JSON that is input

```python
import json
data =  json.dumps({"title":"XXX", "authors":["XXX","XXX"], "publisher":"XXX", "publish_date":"XXX"})
```

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> = ol.Edition.json_to_book(data)
```

### Note:
Method is still not done properly. Related [Issue](https://github.com/internetarchive/openlibrary-client/issues/101)

## 3. Fetching Book Arguments from OL Edition JSON

Creates Book Arguments from OL Edition JSON

```python
import json
json = {"edition_olid":"XXX", "authors":["XXX","XXX"], "work_olid":"XXX"}
```

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> = ol.Edition._ol_edition_json_to_book_args(data)
```

## 4. Retrieving book from Open Library using Identifiers

Retrieves a single book from OpenLibrary as json by isbn or olid or ociad or lccn or oclc or olid.

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> ol.Edition.get(olid=u'OL25944230M')
```

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> ol.Edition.get(isbn=u'9706664998')
```

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> ol.Edition.get(oclc=u'893562252')
```

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> ol.Edition.get(lccn=u'XXX')
```

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> ol.Edition.get(ocaid=u'XXX')
```

## 5. Get Open Library Edition JSON 

Looks up a key (LCCN, OCLC, ISBN10/13, OCAID) in OpenLibrary and returns a matching olid if a match exists.

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> ol.Edition.get_metadata(u'ISBN', u'9780747550303')
```

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> ol.Edition.get_metadata(u'LCCN', u'XXX')
```

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> ol.Edition.get_metadata(u'OCLC', u'XXX')
```

```python
>>> from olclient import OpenLibrary
>>> ol = OpenLibrary()
>>> ol.Edition.get_metadata(u'OCAID', u'XXX')
```

## Process to add an Edition to Open Library

### Note:
Please ensure you have a bot account to run this.

```python
>>> from olclient.openlibrary import OpenLibrary
>>> ol = OpenLibrary()
>>> edition = ol.Edition.get(u'OL25952968M')
>>> authors = edition.authors
>>> work = edition.work
>>> work.add_bookcover(u'https://covers.openlibrary.org/b/id/7451891-L.jpg')
>>> edition.add_bookcover(u'https://covers.openlibrary.org/b/id/7451891-L.jpg')
```
