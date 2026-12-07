FROM ubuntu

RUN apt-get update

RUN apt-get install -y curl

RUN curl -sL https://deb.nodesource.com/setup_26.x | bash -

RUN apt-get upgrade -y
    RUN apt-get install -y nodejs


    WORKDIR /app
    COPY package.json package.json
    COPY package-lock.json  package-lock.json

    
    RUN npm install




    COPY docker-node/main.js main.js



    
    ENTRYPOINT ["node", "main.js"]

    