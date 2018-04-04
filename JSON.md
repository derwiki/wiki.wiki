### List all paths in a JSON structure
```bash
 <derwiki.json jq -c 'path(..)|[.[]|tostring]|join("/")' | grep display_url
graphql/user/edge_owner_to_timeline_media/edges/0/node/display_url
graphql/user/edge_owner_to_timeline_media/edges/1/node/display_url
graphql/user/edge_owner_to_timeline_media/edges/2/node/display_url
```