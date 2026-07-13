# Image de base : un Python 3.11 léger
FROM python:3.11-slim

# Informations sur le mainteneur (mets ton nom et ton email)
LABEL maintainer="Franck DJIEDIEU <fdjiedieu@gmail.com>"

# Copier tout le code source de l'API à la racine "/" du conteneur
ADD . /

# Prérequis système nécessaires à l'authentification LDAP de l'API
RUN apt update -y && apt install -y python3-dev libsasl2-dev libldap2-dev libssl-dev gcc

# Installer les paquets Python listés dans requirements.txt
RUN pip3 install -r /requirements.txt

# Créer le dossier de données et le déclarer comme volume
RUN mkdir -p /data
VOLUME /data

# Exposer le port sur lequel l'API écoute
EXPOSE 5000

# Commande lancée au démarrage du conteneur
CMD ["python3", "./student_age.py"]
