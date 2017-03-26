### Get artists
* Description: Get the list of artist from database or data source. Should show the index of page and the offset. (Default has 10 artists in the list and query from the database.)
* Options:
    * index: The index of page.
    * offset: The number of artist in the page.
    * source: db | spotify
* Output: JSON pretty print.

### Get artist
* Description: Get the artist, the albums of the artist and the tracks of the artist's album from the database or the data source. (Default query the data from the database.)
* Parameter:
    * target: artist name
* Options:
    * source: db | spotify
* Output: JSON pretty print.

### Get album
* Description: Get the album and the tracks of the album from the database or the data source. (Default query the data from the database.)
* Parameter:
    * target: album name
* Options:
    * source: db | spotify
* Output: JSON pretty print.

### Get track
* Description: Get the track and the music video link of the track name from the database or the data source. (Default query the data from the database.)
* Parameter:
    * target: track name
* Options:
    * source: db | spotify
* Output: JSON pretty print.

### Raw SQL command
* Description: Get the result of the raw SQL command.
* Parameter:
    * command: SQL command which is supported by PostgreSQL.
* Output: JSON pretty print.

### Message Queue Testing
* Description: Try to enqueue and dequeue of the message which is wrapped by server side. (Default don't use the scheduled message)
* Parameter:
    * message: The message need to be queue.
* Options:
    * mechanism: default | scheduled
* Output: JSON pretty print.

### Query the version of the server


### Query the CPU status and memory status of the service.
