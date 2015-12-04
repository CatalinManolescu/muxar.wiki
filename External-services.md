**External services used to get media information:**
* [Spotify](https://developer.spotify.com/)  
* [MusicBrainz](https://musicbrainz.org/)

##Spotify
[API](https://developer.spotify.com/web-api/endpoint-reference/)  
[API-TUTORIAL](https://developer.spotify.com/web-api/code-examples/#web-api-tutorial)

###Examples
**Get list of featured playlists** https://developer.spotify.com/web-api/get-list-featured-playlists/  
**Get list of new releases** https://developer.spotify.com/web-api/get-list-new-releases/  
**Get a list of categories** https://developer.spotify.com/web-api/get-list-categories/  
**Get a category's playlists** https://developer.spotify.com/web-api/get-categorys-playlists/  


##MusicBrainz
[XML API](https://musicbrainz.org/doc/Development/XML_Web_Service/Version_2)  
[JSON API](https://musicbrainz.org/doc/Development/JSON_Web_Service)  
[Database Scema](https://musicbrainz.org/doc/MusicBrainz_Database/Schema)  

###Examples
**Search index**: artist, release, release-group, recording, work, label
**Generic search**  http\://musicbrainz.org/ws/2/<search_index>/?query=<[lucene_query_syntax](https://lucene.apache.org/core/4_3_0/queryparser/org/apache/lucene/queryparser/classic/package-summary.html#package_description)>
* Search Romanian releases http://musicbrainz.org/ws/2/release/?query=country:ro
