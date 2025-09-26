# ETAPA BUILD
FROM golang:1.21 AS build
WORKDIR /src
COPY main.go .
RUN go mod init go-sample && go build -o app .

# ESTAPA 2 UP
FROM alpine:latest
WORKDIR /app
COPY --from=build /src/app .
CMD [ "./app" ]