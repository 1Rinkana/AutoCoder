FROM postgres:18
ENV POSTGRES_USER=word \
    POSTGRES_PASSWORD=language \
    POSTGRES_DB=longest_word
EXPOSE 7575
COPY init-db.sql /docker-entrypoint-initdb.d/init-db.sql
COPY populate.sql /docker-entrypoint-initdb.d/populate.sql
CMD ["postgres"]
