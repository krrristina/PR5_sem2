FROM golang:1.25-alpine AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 go build -mod=vendor -o tasks ./services/tasks/cmd/tasks

FROM alpine:latest
WORKDIR /app
COPY --from=builder /app/tasks .
EXPOSE 8082
CMD ["./tasks"]