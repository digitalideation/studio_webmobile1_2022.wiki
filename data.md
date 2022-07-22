# Data sources and formats

## Types of data
### Unstructured data
  - Does not have a predefined data model or schmema. Instead, it is often text-heavy. 
  - Is harder to process by an algorithm.
  - Is very common

*Examples*

Text documents, photos, videos.

<code>
History of the Lucerne University of Applied Sciences and Arts  History in brief

Established in 1997, the Lucerne University of Applied Sciences and Arts is the applied university of the six Central Swiss cantons Lucerne, Uri, Schwyz, Obwalden, Nidwalden and Zug. It is by a clear margin the largest educational institution in the region.

1996: the Federal University of Applied Sciences Act, the legal framework underpinning Switzerland’s applied universities, comes into force. Its objective is to implement a dual education system in Switzerland at tertiary level and boost the country’s economic performance and innovation. The applied universities will be created by converting and merging existing professional colleges in the various Swiss regions. Central Switzerland files a formal request with the Federal Department of Economic Affairs for the establishment and running of the Fachhochschule Zentralschweiz (FHZ – University of Applied Sciences of Central Switzerland), beginning in the 1997/1998 academic year.  
</code>

Source [HSLU website](https://www.hslu.ch/en/lucerne-university-of-applied-sciences-and-arts/about-us/portrait/history/)



Read more on [Wikipedia](https://en.wikipedia.org/wiki/Unstructured_data).

### Structured data
- Follows a fixed schema (e.g. a relational model) and is highly organized
- Can easily be processed by an algorithm
- May be supported by query languages such as SQL
- Is typically tailored to a specific use case.

*Examples*

The content of a relational database, spreadsheets.

| ID Person | Name     | Vorname | Strasse        | PLZ  | Ort   | E-Mail                        | Tel Mobile       | Studienjahrgang | Vertiefung       | Ausbildungsform | Matrikel-Nr. |
| --------- | -------- | ------- | -------------- | ---- | ----- | ----------------------------- | ---------------- | --------------- | ---------------- | --------------- | ------------ |
| 1542457   | Muster | Max | Haupstrasse 22 | 6032 | Emmen | muster.max@stud.hslu.ch | +41 ******** | I.BSCI\_DI.2101 | Digital Ideation | Vollzeitstudium | 21-xx-xxx   |
| 1542457   | Muster | Alice | Dorfstrasse 1 | 6343 | Rotkreuz | muster.alice@stud.hslu.ch | +41 ******** | I.BSCI\_DI.2101 | Digital Ideation | Vollzeitstudium | 21-xx-xxx   |

Read more on [Wikipedia](https://en.wikipedia.org/wiki/Data_model)

### Semi-structured data
- Does not have a fixed schema, but still has some structure, such as tags.
- Is more flexible than structured data.


*Examples*
 
HTML documents, JSON, XML, emails (which include meta-data such as the sender, receiver etc.), markdown documents

```

    <!doctype html>
    <html>
    <head>
    <title>Why you should study Digital Ideation</title>
    <meta name="description" content="Reasons for studying Digital Ideation">
    </head>
    <body>
        <h1>Why you should study Digital Ideation</h1>

        <ul>
            <li>You will have the best peers</li>
            <li>The projects are so much fun</li>
        </ul>
    </body>
    </html>

```


Read more on [Wikipedia](https://en.wikipedia.org/wiki/Semi-structured_data)


## Sources
- Open data
    - files
    - webservices
- Record your own
- Extract
    - automatically (e.g. from photos)
    - manually

## Formats
- JSON
- XML
- CSV
- GeoJSON
- KML
- GPX


## Tools
- Mapbox
- Excel
- Postman