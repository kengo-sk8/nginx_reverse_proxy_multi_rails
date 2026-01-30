FROM nginx:latest

RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y \
    curl && \
    rm -rf /var/lib/apt/lists/*
RUN rm -f /etc/nginx/conf.d/default.conf

COPY ./conf/web.conf /etc/nginx/conf.d/web.conf
COPY ./error_page /usr/share/nginx/html

EXPOSE 80 81 82

CMD ["nginx", "-g", "daemon off;"]
