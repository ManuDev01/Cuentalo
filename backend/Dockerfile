FROM golang:1.27.5-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app/server ./cmd/api

# FROM alpine:3.20
# RUN apk add --no-cache ca-certificates tzdata && \
#     addgroup -S app && adduser -S app -G app
# WORKDIR /app
# COPY --from=build /app/server /app/server
# USER app
# ENV PORT=8080 TZ=America/Caracas
# EXPOSE 8080
# CMD ["/app/server"]

FROM gcr.io/distroless/static-debian12
COPY --from=build /app/server /app/server
ENV PORT=8080
EXPOSE 8080
CMD ["/app/server"]
