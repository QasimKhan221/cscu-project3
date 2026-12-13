FROM golang:1.22-alpine AS build
WORKDIR /app
COPY go.mod go.sum* ./
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o server .

FROM alpine:latest AS runtime
WORKDIR /app
COPY --from=build /app/server .
EXPOSE 9090
CMD ["./server"]
