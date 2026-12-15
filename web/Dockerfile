FROM golang:alpine AS build

WORKDIR /go

COPY . .

RUN go build -o dispatcher dispatcher.go

FROM alpine

WORKDIR /app

COPY --from=build /go/dispatcher .
COPY --from=build /go/static ./static

CMD ["./dispatcher"]