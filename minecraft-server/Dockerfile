FROM eclipse-temurin:17-jre

WORKDIR /server

COPY . .

RUN echo "eula=true" > eula.txt

CMD java -Xmx512M -Xms512M -jar paper.jar nogui