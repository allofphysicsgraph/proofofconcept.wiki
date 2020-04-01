## clean up docker images
`docker images | grep "<none>                              <none>" | tr -s " " | cut -d' ' -f3 | xargs docker rmi`