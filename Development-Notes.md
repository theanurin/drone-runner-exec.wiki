# Development Notes

## Export Platform Variables

```shell
export GOOS=darwin
export GOARCH=arm64
```

## Build

```shell
rm -rf release/ && docker run --rm --interactive --tty \
    --volume "$(pwd)":/build --workdir /build --volume drone-runner-exec-deps:/go\
    --env GO111MODULE=on --env GOPATH="/go" --env CGO_ENABLED="0" \
    --env GOOS --env GOARCH \
    golang:1.17 \
        go build -o release/${GOOS}/${GOARCH}/drone-runner-exec
```

## Launch Runner

```shell
export DRONE_RPC_SECRET="SET_SECRET"
export DRONE_RPC_HOST="drone.example.org"
export DRONE_RPC_PROTO="https"

export DRONE_RUNNER_CAPACITY="0"
export DRONE_HTTP_BIND="127.0.0.1:9000"
export DRONE_UI_DISABLE="false"
export DRONE_UI_USERNAME="admin"
export DRONE_UI_PASSWORD="admin"
export DRONE_LOG_FILE="$(pwd)/drone-runner.log"
export DRONE_RUNNER_LABELS="role:builder,builder.type:local"
export DRONE_DEBUG="true"
export DRONE_TRACE="true"
# Set DRONE_PLATFORM_OS and DRONE_PLATFORM_ARCH to poll pipelines with default(undefined) platform
#export DRONE_PLATFORM_OS="linux"
#export DRONE_PLATFORM_ARCH="amd64"
./release/${GOOS}/${GOARCH}/drone-runner-exec daemon
```

## Make Some Work For Drone

Create a repo and enable it in Drone.

```yaml
# .drone.yml

type: exec
kind: pipeline
name: stage1

node:
  role: builder
  builder.type: local

platform:
  os: darwin
  arch: arm64

steps:
- name: welcome
  commands:
  - |
    echo "Run on agent '$$(hostname -s)'"
- name: hello
  commands:
  - |
    echo "Hello, World!!!"

---

type: exec
kind: pipeline
name: stage2

platform:
  os: darwin
  arch: arm64

node:
  role: builder
  builder.type: local

steps:
- name: welcome
  commands:
  - |
    echo "Run on agent '$$(hostname -s)'"
- name: hello
  commands:
  - |
    echo "Hello, World!!!"
```
