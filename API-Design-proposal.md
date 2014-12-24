Documentation
=============
Reading list is a service that help to synchronize articles url in between device of the same person.
Data model
==========
Articles
~~~~~~~~
+--------------------+------------+----------------------------------+
| Attribute          | Type       | Comment                          |
+====================+============+==================================+
| **id**             | UUID       |                                  |
+--------------------+------------+----------------------------------+
| **last_modified**  | Timestamp  | server timestamp                 |
+--------------------+------------+----------------------------------+
| **given_url**      | URL        |                                  |
+--------------------+------------+----------------------------------+
| **given_title**    | String(255)|                                  |
+--------------------+------------+----------------------------------+
| **resolved_url**   | URL        |                                  |
+--------------------+------------+----------------------------------+
| **resolved_title** | String(255)|                                  |
+--------------------+------------+----------------------------------+
| **excerpt**        | Text       | first 200 words of the article   |
+--------------------+------------+----------------------------------+
| **status**         | Enum       | {0: OK, 1: archived, 2: deleted} |
+--------------------+------------+----------------------------------+
| **favorite**       | Boolean    |                                  |
+--------------------+------------+----------------------------------+
| **is_article**     | Boolean    |                                  |
+--------------------+------------+----------------------------------+
| **word_count**     | Integer    |                                  |
+--------------------+------------+----------------------------------+
| **unread**         | Boolean    |                                  |
+--------------------+------------+----------------------------------+
| **added_by**       | Device     | device name #23                  |
+--------------------+------------+----------------------------------+
| **added_on**       | Timestamp  | device timestamp                 |
+--------------------+------------+----------------------------------+
| **stored_on**      | Timestamp  | server timestamp                 |
+--------------------+------------+----------------------------------+
| **marked_read_by** | Device     | device name #23                  |
+--------------------+------------+----------------------------------+
| **marked_read_on** | Timestamp  | device timestamp                 |
+--------------------+------------+----------------------------------+
| **read_position**  | Integer    | Words read from the beginning    |
+--------------------+------------+----------------------------------+
API
===
GET /articles
-------------
**Requires an FxA Oauth authentication**
Returns all articles of a given user.
The returned value is a json mapping containing:
- **items**: the list of articles
- **meta**: a json mapping containing:
    - **total**: number of items total
    - **per_page**: number of items per page
    - **page**: current page
`See all article attributes <https://github.com/mozilla-services/readinglist/issues/5>`_
Pagination
~~~~~~~~~~
**/articles?page=1&per_page=20**
Filtering
~~~~~~~~~
**Single value**
* **/articles?status=unread**
**Multiple values**
* **/articles?status=read,archived**
**Range values**
* **/articles?last_modified_min=1419410000&last_modified_max=1434510000**
:note:
    Will return an error if an attribute is unknown.
Sorting
~~~~~~~
* **/articles?sort=-last_modified,title**
:note:
    Will return an error if an attribute is unknown.
Combining all parameters
~~~~~~~~~~~~~~~~~~~~~~~~
**/articles?sort=-last_modified&last_modified_max=1434510000&page=1&per_page=20
List of available url parameters
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
 - page: int
 - per_page: int
 - sort: list
 - last_modified_after: timestamp
POST /articles
--------------
**Requires an FxA Oauth authentication**
Used to create an article on the server. The POST body is a JSON
mapping containing:
Mandatory
~~~~~~~~~
- **given_url**
- **given_title**
- **added_by**: name of device (through Header ? User-Agent ? Session ?)
- **added_on**: device timestamp
Optional
~~~~~~~~
- **excerpt**
- **favorite**
- **unread**
- **status**
- **is_article**
Default
~~~~~~~
For v1, the server will assign default values to the following attributes:
- **resolved_url**: **given_url**
- **resolved_title**: **given_title**
- **excerpt**: empty text
- **status**: 0-OK
- **favorite**: false
- **unread**: true
- **is_article**: true
- **last_modified**: current server timestamp
- **stored_on**: current server timestamp
- **marked_read_by**: null
- **marked_read_on**: null
- **word_count**: null
For v2, the server will fetch the content, and assign the following attributes with actual values:
* **resolved_url**: the final URL obtain after all redirections resolved
* **resolved_title**: The fetched page's title (content of <title>)
* **excerpt**: The first 200 words of the article
* **word_count**: Total word count of the article
GET /articles/<id>
------------------
**Requires an FxA Oauth authentication**
Returns a specific article by its id.
DELETE /articles/<id>
---------------------
**Requires an FxA Oauth authentication**
Delete a specific article by its id.
PATCH|POST /articles/<id>
-------------------------
**Requires an FxA Oauth authentication**
Modify a specific article by its id. The PATCH body is a JSON
mapping containing a subset of articles fields.
Optional
~~~~~~~~
- **given_title**
- **excerpt**
- **favorite**
- **unread**
- **status**
- **is_article**
:note:
    **last_modified** is updated to the current server timestamp.
:note:
    If **unread** is change back to true, we need to change automatically
    **mark_read_by** and **mark_read_on** to null.
Authentication
==============
OAuth token
-----------
In your requests, use the OAuth token with this header:
::
    Authorization: Bearer <oauth_token>
Obtain the token
~~~~~~~~~~~~~~~~
* Navigate the client to ``/v1/fxa-oauth/login``, it will be redirected to FxA login form
* After submitting the credentials on FxA content server, it will be redirect
  to ``/v1/fxa-oauth/token``, which provides the OAuth token in a JSON object.
.. code-block:: JSON
    {
        "token": "oihyvuh-fefe-ldpieo98963fyhrn"
    }
