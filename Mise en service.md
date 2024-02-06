# CAS1 - Mise en service 

> Raw Doc

## Début

Deploy VM Linux Debian 12 - Docker Controller

### Specs

![image-20240123134012028](assets/image-20240123134012028.png)

```
Network Adapter : VM Net 7 (NAT)
Réseau : 10.0.0.0/24 
Gateway : 10.0.0.2
[X] Connect host to virtual adapter
[ ] Use local DHCP
```

```
IP : 10.0.0.100 /24
GW : 10.0.0.2
root -> Pa$$w0rd
cpnv -> Pa$$w0rd
```

```
Softwar Selection
Remove everything exept
[x] SSH Server
[x] Standard system utilities
```

---

```
su root
apt-get update
apt install sudo

sudo usermod -aG sudo cpnv
su cpnv

sudo apt update
```

```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo docker run hello-world

[Output]
cpnv@cas1-dockerctrl:~$ sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
c1ec31eb5944: Pull complete
Digest: sha256:4bd78111b6914a99dbc560e6a20eab57ff6655aea4a80c50b0c5491968cbc2e6
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

cpnv@cas1-dockerctrl:~$
```

SRC : https://docs.docker.com/engine/install/debian/

## Premiers test docker compose

### LDAP

```yaml
sudo nano compose.yaml

[Test Compose LDAP]

version: '2'
services:
  ldap:
    image: osixia/openldap:1.5.0
    container_name: ldap
    environment:
        - LDAP_ORGANISATION=rahasak
        - LDAP_DOMAIN=rahasak.com
        - LDAP_BASE_DN=dc=rahasak,dc=com
        - LDAP_ADMIN_PASSWORD=rahasak
    ports:
        - 389:389 
        - 636:636 
```

```markdown
> Commandes Docker

[Liste les containers actifs]
docker ps
[Up / Down Compose en entier]
sudo docker compose up -d
sudo docker compose down -d

docker exec -it <mycontainer> bash
docker exec -it <mycontainer> ip addr
docker exec -it <mycontainer> sh
```

```markdown
# Stop all containers
sudo docker stop `sudo docker ps -qa`

# Remove all containers
sudo docker rm `sudo docker ps -qa`

# Remove all images
sudo docker rmi -f `sudo docker images -qa `

# Remove all volumes
sudo docker volume rm $(sudo docker volume ls -q)
sudo docker volume rm $(sudo docker volume ls -qf dangling="true")

# Remove all networks
sudo docker network rm `sudo docker network ls -q`

# All Remove
sudo docker stop `sudo docker ps -qa`
sudo docker rm `sudo docker ps -qa`
sudo docker rmi -f `sudo docker images -qa `
sudo docker volume rm $(sudo docker volume ls -q)
sudo docker volume rm $(sudo docker volume ls -qf dangling="true")

# Your installation should now be all fresh and clean.

# The following commands should not output any items:
sudo docker ps -a
sudo docker images -a
sudo docker volume ls

# The following command show only show the default networks:
sudo docker network ls
```


```markdown
sudo nano compose.yaml
[Modify Compose LDAP for CAS]

Adresse ldap.cpnv-cas1.ch
Domaine de base dc=cpnv-cas1,dc=ch
Utilisateur dc=People,dc=cpnv-cas1,dc=ch
Protocole LDAPS
Port 389 : Port LDAP de base
Port 636 : Port LDAPS

L'annuaire aura 2 utilisateurs
- user01 -> password : Pa$$w0rd301
- user02 -> password : Pa$$w0rd302
```

```yaml
sudo nano compose.yaml

[Test Compose LDAP]

version: '2'
services:
  ldap:
    image: osixia/openldap:1.5.0
    container_name: ldap
    environment:
        - LDAP_ORGANISATION=cpnvcas1
        - LDAP_DOMAIN=cpnvcas1.ch
        - LDAP_BASE_DN=dc=cpnvcas1,dc=ch
        - LDAP_ADMIN_PASSWORD=Passw0rd
    ports:
        - 389:389 
        - 636:636 
```

```
ldapsearch -x -h 192.168.2.61 -p 389 -D "testuser@ldap.thoughtspot.com" -W -b "dc=ldap,dc=thoughtspot,dc=com" cn

docker exec -it <mycontainer> bash

ldapsearch -x -h 172.22.0.2 -p 389 -D "admin@cpnvcas1.ch" -W -b "dc=cpnvcas1,dc=ch" cn

ldapsearch -x -h 172.23.0.2 -D 'admin@cpnvcas1.ch' -W -b 'cn=users,dc=cpnvcas1,dc=ch'

ldapsearch -x -h 172.24.0.2 -D 'admin@cas.ch' -W -b 'cn=users,dc=cas,dc=ch'

ldapsearch -x -b dc=cas,dc=cas,dc=ch -D "cn=admin,dc=cas,dc=cas,dc=ch" -w admin

```

```yaml
version: '2'
services:
  ldap:
    image: osixia/openldap:1.2.0
    container_name: ldap
    command: --copy-service
    environment:
      LDAP_SSL_HELPER_PREFIX: "ldap"
      LDAP_TLS_VERIFY_CLIENT: "never"
    tty: true
    stdin_open: true
    volumes:
      - ./ldif:/container/service/slapd/assets/config/bootstrap/ldif/custom
    ports:
      - "389:389"
      - "636:636"
    domainname: "ldap.example.org" # important: same as hostname
    hostname: "ldap.example.org"
```

```
That's the structure you'll find:

- dc=example,dc=org
    - cn=**admin**
    - ou=**Groups**
        - cn=**Administrator**
        - cn=**Developers**
    - ou=**People**
        - cn=**leonardo**
        - cn=**marpontes**
        - cn=**zach**
```

```
ldapsearch -x -b dc=example,dc=org -D "cn=admin,dc=example,dc=org" -w admin
```

SRC : https://garagenum.gitlab.io/doc/divers/devops/sso/sso-ldap/

## Add USERS LDAP - Base OK

```yml
cpnv@cas1-dockerctrl:~$ cat docker-compose.yml
version: '2'
services:
  ldap:
    image: osixia/openldap:1.2.0
    container_name: ldap
    command: --copy-service
    environment:
      LDAP_SSL_HELPER_PREFIX: "ldap"
      LDAP_TLS_VERIFY_CLIENT: "never"
    tty: true
    stdin_open: true
    volumes:
      - ./ldif:/container/service/slapd/assets/config/bootstrap/ldif/custom
    ports:
      - "389:389"
      - "636:636"
    domainname: "ldap.example.org" # important: same as hostname
    hostname: "ldap.example.org"
cpnv@cas1-dockerctrl:~$
```

```yml
cpnv@cas1-dockerctrl:~/ldif$ cat directory.ldif

# --- OUs -------------------------------------

dn: ou=Groups,dc=example,dc=org
objectClass: organizationalunit
objectClass: top
ou: Groups

dn: ou=People,dc=example,dc=org
objectClass: organizationalunit
objectClass: top
ou: People


# --- People ----------------------------------

dn: cn=marpontes,ou=People,dc=example,dc=org
objectClass: person
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: top
cn: marpontes
userpassword: pass
givenname: Marcello
sn: Pontes
mail: marcello@oncase.com.br
uid: 1001

dn: cn=zach,ou=People,dc=example,dc=org
objectClass: person
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: top
cn: zach
userpassword: pass
givenname: Zachary
sn: Zeus
mail: zach@oncase.com.br
uid: 1002

dn: cn=leonardo,ou=People,dc=example,dc=org
objectClass: person
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: top
cn: leonardo
userpassword: pass
givenname: Leonardo
sn: Luiz
mail: zach@oncase.com.br
uid: 1003


# --- Groups ----------------------------------

dn: cn=Administrator,ou=Groups,dc=example,dc=org
objectClass: groupofuniquenames
objectClass: top
ou: Groups
cn: Administrator
uniquemember: cn=marpontes, ou=People, dc=example,dc=org

dn: cn=Developers,ou=Groups,dc=example,dc=org
objectClass: groupofuniquenames
objectClass: top
ou: Groups
cn: Administrator
uniquemember: cn=marpontes, ou=People, dc=example,dc=org
uniquemember: cn=zach, ou=People, dc=example,dc=org
uniquemember: cn=leonardo, ou=People, dc=example,dc=org

cpnv@cas1-dockerctrl:~/ldif$
```

#### Modifications pour CAS1 : users

```yml
cpnv@cas1-dockerctrl:~$ cat docker-compose.yml

version: '2'
services:
  ldap:
    image: osixia/openldap:1.2.0
    container_name: ldap
    command: --copy-service
    environment:
      LDAP_SSL_HELPER_PREFIX: "ldap"
      LDAP_TLS_VERIFY_CLIENT: "never"
    tty: true
    stdin_open: true
    volumes:
      - ./ldif:/container/service/slapd/assets/config/bootstrap/ldif/custom
    ports:
      - "389:389"
      - "636:636"
    domainname: "ldap.example.org" # important: same as hostname
    hostname: "ldap.example.org"

cpnv@cas1-dockerctrl:~$
```

```yml
cpnv@cas1-dockerctrl:~/ldif$ cat directory.ldif
# --- OUs -------------------------------------

dn: ou=Groups,dc=example,dc=org
objectClass: organizationalunit
objectClass: top
ou: Groups

dn: ou=People,dc=example,dc=org
objectClass: organizationalunit
objectClass: top
ou: People

# --- People ----------------------------------

dn: cn=user1,ou=People,dc=example,dc=org
objectClass: person
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: top
cn: user1
userpassword: pass
givenname: User1
sn: Name1
mail: user1@oncase.com.br
userPassword: password
uid: 1001

dn: cn=user2,ou=People,dc=example,dc=org
objectClass: person
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: top
cn: user2
userpassword: pass
givenname: User2
sn: Name2
mail: user2@oncase.com.br
userPassword: password
uid: 1002

# --- Groups ----------------------------------

dn: cn=Administrator,ou=Groups,dc=example,dc=org
objectClass: groupofuniquenames
objectClass: top
ou: Groups
cn: Administrator
uniquemember: cn=user1,ou=People,dc=example,dc=org
uniquemember: cn=user2,ou=People,dc=example,dc=org

dn: cn=Developers,ou=Groups,dc=example,dc=org
objectClass: groupofuniquenames
objectClass: top
ou: Groups
cn: Administrator
uniquemember: cn=user1,ou=People,dc=example,dc=org
uniquemember: cn=user2,ou=People,dc=example,dc=org

cpnv@cas1-dockerctrl:~/ldif$
```


```
ldapsearch -x -b dc=example,dc=org -D "cn=admin,dc=example,dc=org" -w admin

ldapsearch -x -b dc=example,dc=org -D "cn=admin,dc=example,dc=org" -w admin '(givenname=User2)'

ldapsearch -x -b dc=example,dc=org -D "cn=user2,ou=People,dc=example,dc=org" -w pass
```

#### Modification CAS : dc=example 

```yml
cpnv@cas1-dockerctrl:~$ cat docker-compose.yml

version: '2'
services:
  ldap:
    image: osixia/openldap:1.2.0
    container_name: ldap
    command: --copy-service
    environment:
      LDAP_SSL_HELPER_PREFIX: "ldap"
      LDAP_TLS_VERIFY_CLIENT: "never"
    tty: true
    stdin_open: true
    volumes:
      - ./ldif:/container/service/slapd/assets/config/bootstrap/ldif/custom
    ports:
      - "389:389"
      - "636:636"
    domainname: "ldap.example.org" # important: same as hostname
    hostname: "ldap.example.org"

cpnv@cas1-dockerctrl:~$
```

```yml
cpnv@cas1-dockerctrl:~/ldif$ cat directory.ldif
# --- OUs -------------------------------------

dn: ou=Groups,dc=example,dc=org
objectClass: organizationalunit
objectClass: top
ou: Groups

dn: ou=People,dc=example,dc=org
objectClass: organizationalunit
objectClass: top
ou: People

# --- People ----------------------------------

dn: cn=user1,ou=People,dc=example,dc=org
objectClass: person
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: top
cn: user1
userpassword: pass
givenname: User1
sn: Name1
mail: user1@oncase.com.br
userPassword: password
uid: 1001

dn: cn=user2,ou=People,dc=example,dc=org
objectClass: person
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: top
cn: user2
userpassword: pass
givenname: User2
sn: Name2
mail: user2@oncase.com.br
userPassword: password
uid: 1002

# --- Groups ----------------------------------

dn: cn=Administrator,ou=Groups,dc=example,dc=org
objectClass: groupofuniquenames
objectClass: top
ou: Groups
cn: Administrator
uniquemember: cn=user1,ou=People,dc=example,dc=org
uniquemember: cn=user2,ou=People,dc=example,dc=org

dn: cn=Developers,ou=Groups,dc=example,dc=org
objectClass: groupofuniquenames
objectClass: top
ou: Groups
cn: Administrator
uniquemember: cn=user1,ou=People,dc=example,dc=org
uniquemember: cn=user2,ou=People,dc=example,dc=org

cpnv@cas1-dockerctrl:~/ldif$
```

#### Modifications CAS : dc=cas - Semi OK

```
Adresse ldap.cpnv-cas1.ch
Domaine de base dc=cpnv-cas1,dc=ch
Utilisateur dc=People,dc=cpnv-cas1,dc=ch
Protocole LDAPS
Port 389 : Port LDAP de base
Port 636 : Port LDAPS

L'annuaire aura 2 utilisateurs
- user01 -> password : Pa$$w0rd301
- user02 -> password : Pa$$w0rd302
```

```yml
cpnv@cas1-dockerctrl:~$ cat docker-compose.yml

version: '2'
services:
  ldap:
    image: osixia/openldap:1.2.0
    container_name: ldap
    command: --copy-service
    environment:
      LDAP_SSL_HELPER_PREFIX: "ldap"
      LDAP_TLS_VERIFY_CLIENT: "never"
      LDAP_ORGANISATION: "cas"
      LDAP_DOMAIN: "cas.local"
      LDAP_BASE_DN: "dc=cas,dc=local"
      LDAP_ADMIN_PASSWORD: "password"
    tty: true
    stdin_open: true
    volumes:
      - ./ldif:/container/service/slapd/assets/config/bootstrap/ldif/custom
    ports:
      - "389:389"
      - "636:636"
    domainname: "ldap.cas.local" # important: same as hostname
    hostname: "ldap.cas.local"

cpnv@cas1-dockerctrl:~$
```

```yml
cpnv@cas1-dockerctrl:~/ldif$ cat directory.ldif
# --- OUs -------------------------------------

dn: ou=Groups,dc=cas,dc=local
objectClass: organizationalunit
objectClass: top
ou: Groups

dn: ou=People,dc=cas,dc=local
objectClass: organizationalunit
objectClass: top
ou: People

# --- People ----------------------------------

dn: cn=user1,ou=People,dc=cas,dc=local
objectClass: person
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: top
cn: user1
givenname: User1
sn: Name1
mail: user1@oncase.com.br
userpassword: Pa$$w0rd301
uid: 1001

dn: cn=user2,ou=People,dc=cas,dc=local
objectClass: person
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: top
cn: user2
givenname: User2
sn: Name2
mail: user2@oncase.com.br
userpassword: Pa$$w0rd302
uid: 1002

# --- Groups ----------------------------------

dn: cn=Administrator,ou=Groups,dc=cas,dc=local
objectClass: groupofuniquenames
objectClass: top
ou: Groups
cn: Administrator
uniquemember: cn=user1,ou=People,dc=cas,dc=local
uniquemember: cn=user2,ou=People,dc=cas,dc=local

dn: cn=Developers,ou=Groups,dc=cas,dc=local
objectClass: groupofuniquenames
objectClass: top
ou: Groups
cn: Administrator
uniquemember: cn=user1,ou=People,dc=cas,dc=local
uniquemember: cn=user2,ou=People,dc=cas,dc=local

cpnv@cas1-dockerctrl:~/ldif$
```

```
[Test OK]

ldapsearch -x -b dc=cas,dc=local -D "cn=admin,dc=cas,dc=local" -w password

```

```
    environment:
        - LDAP_ORGANISATION=cas
        - LDAP_DOMAIN=cas.local
        - "LDAP_BASE_DN=dc=cas,dc=local"
        - LDAP_ADMIN_PASSWORD=password
```

```
Pa$$w0rd301 passe pas, reteste avec des "" ou echapés / \
```

https://docs.ruan.dev/docker/openldap-with-ui/

### WordPress

Specs
```
- wordpress.cpnv-cas1.ch
- Configuration de la connexion unique (SSO) pour Word Press
- Les utilisateurs `user01` et `user02` ont un compte validé sur ce serveur
```

SSO ? 
![](Pasted%20image%2020240206140929.png)
#### Wordpress base
[Source](https://github.com/docker/awesome-compose/blob/master/wordpress-mysql/compose.yaml)

```yaml
services:
  db:
    # We use a mariadb image which supports both amd64 & arm64 architecture
    image: mariadb:10.6.4-focal
    # If you really want to use MySQL, uncomment the following line
    #image: mysql:8.0.27
    command: '--default-authentication-plugin=mysql_native_password'
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
    expose:
      - 3306
      - 33060
  wordpress:
    image: wordpress:latest
    ports:
      - 80:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=wordpress
      - WORDPRESS_DB_PASSWORD=wordpress
      - WORDPRESS_DB_NAME=wordpress
volumes:
  db_data:

```

First test wordpress + LDAP
```yaml 
version: '2'
services:
  ldap:
    image: osixia/openldap:1.2.0
    container_name: ldap
    command: --copy-service
    environment:
      LDAP_SSL_HELPER_PREFIX: "ldap"
      LDAP_TLS_VERIFY_CLIENT: "never"
      LDAP_ORGANISATION: "cas"
      LDAP_DOMAIN: "cas.local"
      LDAP_BASE_DN: "dc=cas,dc=local"
      LDAP_ADMIN_PASSWORD: "password"
    tty: true
    stdin_open: true
    volumes:
      - ./ldif:/container/service/slapd/assets/config/bootstrap/ldif/custom
    ports:
      - "389:389"
      - "636:636"
    domainname: "ldap.cas.local" # important: same as hostname
    hostname: "ldap.cas.local"
  db:
    # We use a mariadb image which supports both amd64 & arm64 architecture
    image: mariadb:10.6.4-focal
    # If you really want to use MySQL, uncomment the following line
    #image: mysql:8.0.27
    command: '--default-authentication-plugin=mysql_native_password'
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
    expose:
      - 3306
      - 33060
  wordpress:
    image: wordpress:latest
    ports:
      - 80:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=wordpress
      - WORDPRESS_DB_PASSWORD=wordpress
      - WORDPRESS_DB_NAME=wordpress
volumes:
  db_data:
```

Check Container IP 
```
sudo docker inspect f88551508687 | grep '"IPAddress"'

[Output]
cpnv@cas1-dockerctrl:~$ sudo docker inspect f88551508687 | grep '"IPAddress"'
            "IPAddress": "",
                    "IPAddress": "172.21.0.2",

```

Test WordPress
```
On local PC 

URL : http://10.0.0.100:80

[Output]
```

![](Pasted%20image%2020240206102909.png)

