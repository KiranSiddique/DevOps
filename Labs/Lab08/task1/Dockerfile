FROM ubuntu
LABEL maintainer="23-20911-052@cs.fjwu.edu.pk"
COPY myfile /app/
RUN echo "my text" >> /app/myfile
ADD https://www.python.org/static/community_logos/python-logo.png /app/
WORKDIR /app
CMD ["cat", "myfile"]
