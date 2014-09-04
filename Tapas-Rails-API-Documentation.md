# The API

### POST https://localhost:3000/files

Post to this location to tell tapas_rails to ingest into Fedora, solrize, and send to eXist-db any piece of valid TEI data.

```json
{
  email: "The email address associated with your API token",
  token: "Your API token.  Since there is one (1) user who should have one of these for quite a while, swing by my cubicle and ask me about getting this."
  data: {
    TODO
  }
}
```

### POST https://localhost:3000/collections

TODO

### POST https://localhost:3000/communities

TODO