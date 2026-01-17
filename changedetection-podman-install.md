podman rm -f changedetection

podman run -d --name changedetection \
  --network proxy \
  -v changedetection-data:/datastore:Z \
  --label "traefik.enable=true" \
  --label 'traefik.http.routers.changedetect.rule=Host(`changedetect.az-lab.dev`)' \
  --label "traefik.http.routers.changedetect.entrypoints=websecure" \
  --label "traefik.http.routers.changedetect.tls=true" \
  --label "traefik.http.routers.changedetect.tls.certresolver=le" \
  --label "traefik.http.services.changedetect.loadbalancer.server.port=5000" \
  --label 'traefik.http.routers.changedetect-http.rule=Host(`changedetect.az-lab.dev`)' \
  --label "traefik.http.routers.changedetect-http.entrypoints=web" \
  --label "traefik.http.routers.changedetect-http.middlewares=redirect-to-https" \
  --label "traefik.http.middlewares.redirect-to-https.redirectscheme.scheme=https" \
  --label "traefik.http.middlewares.redirect-to-https.redirectscheme.permanent=true" \
  docker.io/dgtlmoon/changedetection.io:latest
