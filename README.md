# log2curl

Convert AWS CloudWatch Logs Insights query results into ready-to-run cURL commands.
Give log2curl a CloudWatch query ID and it generates one cURL command per log entry, so you can replay real requests locally or against another environment.

## Prerequisites

1. A query ID returned by [`aws logs start-query`](https://docs.aws.amazon.com/cli/latest/reference/logs/start-query.html). See [How to retrieve a query ID](#how-to-retrieve-a-query-id).
2. A mapping from your log fields to the request parts (scheme, host, path, ...). Pass it as flags or save it in a [config file](#generate-config).

## How to retrieve a query ID

There are several ways to get a query ID (e.g., CLI, API, SDK). Here is an example using the AWS CLI:

```bash
aws logs start-query --log-group-names "/aws/apigateway/welcome" "/aws/lambda/Test01" \
--start-time 1598936400000 --end-time 1611464400000 --query-string "fields @timestamp, @message"
```

## Installation

```bash
curl -o log2curl -L https://github.com/whyayen/log2curl/raw/main/bin/log2curl-arm64-darwin

# make it executable
chmod +x ./log2curl

# optional: put it on your PATH
mv ./log2curl /usr/local/bin/
```

> The prebuilt binary above targets macOS on Apple Silicon (arm64).

## Getting started

![log2curl](https://raw.githubusercontent.com/whyayen/log2curl/main/example.png)

Suppose you have logs in CloudWatch. When you search in Logs Insights (AWS Console or AWS CLI), each result looks like this:

```json
{
    "method": "GET",
    "headers.scheme": "https",
    "host": "api.example.com",
    "path": "/users",
    "headers.Authorization": "Bearer abcdef12345",
    "parameters.user": "Lil Wayne",
    "parameters.page": "1",
    "parameters.per_page": "20"
}
```

You also have a query ID from `aws logs start-query`:

```
4ffc3f36-2979-4558-88e8-dbe256d05d20
```

Tell log2curl which field maps to which part of the request, and pass the query ID:

```bash
log2curl --scheme "headers.scheme" --method "method" --host "host" --path "path" --headers-prefix "headers" --parameters-prefix "parameters" cloud-watch -q "4ffc3f36-2979-4558-88e8-dbe256d05d20"
```

Example output:

```
Loading default config...
Start to get query results...
Get query results successfully!
Start to generate cURL command...
Finished. Save file in: log2curl.1719928478.txt
```

log2curl writes the commands to a `.txt` file in the current directory:

```bash
$ ls | grep 'log2curl'
log2curl.1719928478.txt
```

To choose the output path yourself, use `-o`:

```bash
log2curl -o ~/test.txt cloud-watch -q "4ffc3f36-2979-4558-88e8-dbe256d05d20"
```

> **Note:** The output file may contain credentials such as `Authorization` headers. Do not commit or share it.

## Options

| Option | Description |
|---|---|
| `--scheme` | Name of the log field that holds the scheme (e.g., `scheme`) |
| `--method` | Name of the log field that holds the HTTP method (e.g., `method`) |
| `--host` | Name of the log field that holds the host (e.g., `host`) |
| `--path` | Name of the log field that holds the request path (e.g., `path`) |
| `--headers-prefix` | Prefix of the log fields to collect as request headers (e.g., `headers` collects `headers.Authorization`, `headers.Content-Type`, ...) |
| `--parameters-prefix` | Prefix of the log fields to collect as query parameters (e.g., `parameters` collects `parameters.page`, `parameters.per_page`, ...) |
| `--whitelist-headers` | Comma-separated list of headers to keep. See [Whitelist headers](#whitelist-headers) |
| `--custom-host` | Replace the host in every command. See [Custom host](#custom-host) |
| `-o` | Output file path |
| `cloud-watch -q` | CloudWatch query ID |
| `cloud-watch --profile` | AWS profile to use. See [AWS credentials](#aws-credentials) |

### Generate config

Passing the same flags every time is tedious. Generate a config file once and keep your settings there:

```bash
log2curl generate --config
```

On success you will see:

```
Generate default config to $HOME/.log2curl.json successfully
```

```bash
cat ~/.log2curl.json
```

```json
{
  "custom": {
    "host": ""
  },
  "key": {
    "headers_prefix": "headers",
    "host": "host",
    "method": "method",
    "parameters_prefix": "parameters",
    "path": "path",
    "scheme": "scheme"
  },
  "whitelist_headers": [
    "Content-Type",
    "Authorization"
  ]
}
```

## Customize configuration

Open the config file in your editor:

```bash
vim ~/.log2curl.json
```

### Whitelist headers

If a log contains many header fields, you can choose which ones end up in the cURL command.

For example, given this log:

```json
{
    "method": "GET",
    "headers.scheme": "https",
    "host": "api.example.com",
    "path": "/users",
    "headers.Authorization": "Bearer abcdef12345",
    "headers.User-Agent": "something...",
    "headers.Version": "HTTP/1.1",
    "headers.Content-Type": "application/json",
    "parameters.user": "Lil Wayne",
    "parameters.page": "1",
    "parameters.per_page": "20"
}
```

If the request only needs `Authorization` and `Content-Type`, set `whitelist_headers` in `~/.log2curl.json`:

```json
{
  "whitelist_headers": [
    "Authorization",
    "Content-Type"
  ]
}
```

or use the flag:

```bash
log2curl --whitelist-headers "Authorization,Content-Type" cloud-watch -q "4ffc3f36-2979-4558-88e8-dbe256d05d20"
```

### Custom host

To reproduce a **production** log on **staging**, replace the host with `custom.host`:

```json
{
  "custom": {
    "host": "staging.example.com"
  }
}
```

or use the flag:

```bash
log2curl --custom-host "staging.example.com" cloud-watch -q "4ffc3f36-2979-4558-88e8-dbe256d05d20"
```

### Invalid requests

If log2curl cannot parse a field or build a cURL command from a log entry, it writes `invalid request` in its place and continues with the rest:

```
curl -X GET https://example.com/v1/users?page=1&per_page=50 \
 -H 'Authorization: Bearer JzCfIfzMGo'

invalid request

invalid request

curl -X GET https://example.com/v1/items \
 -H 'Authorization: Bearer Czx2341xa'
```

## AWS credentials

log2curl uses the default AWS credentials in your environment, resolved by the AWS SDK. The options below rely on standard AWS SDK behavior.

### Profile

Use the `--profile` option to pick a specific profile:

```bash
log2curl cloud-watch --profile "Tom" -q "4ffc3f36-2979-4558-88e8-dbe256d05d20"
```

or set the `AWS_PROFILE` environment variable:

```bash
export AWS_PROFILE=Tom
```

### Region

log2curl has no region flag. Set the `AWS_REGION` environment variable instead:

```bash
export AWS_REGION=us-west-2
```

### Access keys

To supply credentials directly, set `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`:

```bash
export AWS_ACCESS_KEY_ID=YOUR_AKID
export AWS_SECRET_ACCESS_KEY=YOUR_SECRET_KEY
```

## Known issues

- All parameter values are rendered as strings in the generated cURL command.
