FROM golang:1.21-alpine AS builder
WORKDIR /src
COPY . .
RUN go build -mod=vendor -o /chaincode .

FROM alpine:3.19
COPY --from=builder /chaincode /usr/local/bin/chaincode
ENTRYPOINT ["/usr/local/bin/chaincode"]
