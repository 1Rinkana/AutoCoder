FROM postgres:18
ENV POSTGRES_DB=longest_word
ENV POSTGRES_USER=word
ENV POSTGRES_PASSWORD=language
COPY init.sql /docker-entrypoint-initdb.d/
EXPOSE 5432
