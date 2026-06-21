FROM golang:1.24

WORKDIR /app

COPY . .

RUN go mod tidy
RUN go build -o urlshortener .

EXPOSE 8000
CMD ["./urlshortener"]do