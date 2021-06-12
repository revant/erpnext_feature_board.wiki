Execute following commands:

```shell
wget https://raw.githubusercontent.com/bitnami/bitnami-docker-discourse/master/docker-compose.yml
sed -i -e 's|www.example.com|discourse.localhost|g' docker-compose.yml
docker-compose up -d
```

Wait for discourse container to start then visit http://discourse.localhost

- DISCOURSE_USERNAME: Discourse application username. Default: user
- DISCOURSE_PASSWORD: Discourse application password. Default: bitnami123

https://github.com/bitnami/bitnami-docker-discourse#user-and-site-configuration