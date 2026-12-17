# Typesense Ruby Library [![Gem Version](https://badge.fury.io/rb/typesense.svg)](https://badge.fury.io/rb/typesense) 


Ruby client library for accessing the [Typesense HTTP API](https://github.com/typesense/typesense).

Follows the API spec [here](https://github.com/typesense/typesense-api-spec).

[Typesense](https://typesense.org) is an open source search engine for developers and AI agents. It combines typo-tolerant keyword search with vector, semantic, hybrid, and geo search through one REST API. The quickest way to get a server is [Typesense Cloud](https://cloud.typesense.org), which runs it as a managed cluster. The server is open source, so you can also self-host it.

## Documentation

- [Typesense API reference](https://typesense.org/docs/latest/api/): every endpoint, with Ruby examples.
- [Build a search application](https://typesense.org/docs/guide/building-a-search-application.html): a walk-through from creating a collection to the first search.
- [llms.txt](https://typesense.org/docs/llms.txt): an index of the documentation for LLMs and coding agents. [llms-full.txt](https://typesense.org/docs/llms-full.txt) has the whole documentation in one file.
- Markdown with only Ruby samples: on docs pages that have code samples, replace `.html` with `.ruby.md`, for example [search.ruby.md](https://typesense.org/docs/latest/api/search.ruby.md).

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'typesense'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install typesense

## Get a Typesense server

To use this client you need a Typesense host and an API key.

- **Typesense Cloud:** a managed cluster, with no servers to run or upgrade. [Create a cluster](https://cloud.typesense.org), then generate API keys from the cluster's page. Your nodes look like `xxx.a1.typesense.net`, on port `443` over `https`. A new account can start with a free-tier cluster.
- **Self-hosted:** run the open source server on your own infrastructure. With Docker:

  ```shell
  docker run -p 127.0.0.1:8108:8108 -v "$(pwd)/typesense-data:/data" typesense/typesense:30.2 \
    --data-dir /data --api-key=xyz --enable-cors
  ```

  Your node is then `localhost`, on port `8108` over `http`. See the [installation guide](https://typesense.org/docs/guide/install-typesense.html) for packages and binaries.

Both run the same server and API, so this client works the same with either.

## Usage

Here are some examples with inline comments that walk you through how to use the Ruby client: [examples](examples)

Tests are also a good place to know how the library works internally: [spec](spec)

### Error handling

Error responses from Typesense raise a subclass of `Typesense::Error`. The exception's `message` is the `message` from the API response, and the underlying Faraday response is available as `e.data[:response]` if you need the HTTP status, headers, or raw body:

```ruby
begin
  client.collections['unknown'].retrieve
rescue Typesense::Error::ObjectNotFound => e
  e.message                 # => "Not Found"
  e.data[:response].status  # => 404
  e.data[:response].body    # => raw response body
end
```

Status codes map to these classes: `RequestMalformed` (400), `RequestUnauthorized` (401), `ObjectNotFound` (404), `ObjectAlreadyExists` (409), `ObjectUnprocessable` (422), `ServerError` (5xx), `HTTPStatus0Error` (status 0), and `HTTPError` (any other non-2xx status).

5xx responses and network errors are retried first. Once retries run out, the last error is re-raised, so a network failure surfaces as the original Faraday or `Errno` exception rather than a `Typesense::Error`.

### Keep-alive connections

By default, the client opens a fresh HTTP connection (and TLS handshake) for every request. For high-traffic applications this can dominate request latency. Setting `keep_alive_connections: true` enables persistent connections via the `:net_http_persistent` Faraday adapter:

```ruby
Typesense::Client.new(
  api_key: ENV['TYPESENSE_API_KEY'],
  nodes: [{ host: 'xxx.a1.typesense.net', port: 443, protocol: 'https' }],
  connection_timeout_seconds: 3,
  num_retries: 1,
  keep_alive_connections: true
)
```

Notes:

- Connections are cached per `(thread, node)`. `Net::HTTP` is not thread-safe, so each thread maintains its own keep-alive socket to each Typesense node, and the existing node round-robin still works.
- A cached connection is dropped automatically when a network error occurs, so retries open a fresh socket. We recommend setting `num_retries` to at least `1` so the gem can recover from a server- or load-balancer-side idle timeout transparently.
- Idle sockets are closed after 30 seconds by default. Override with `keep_alive_idle_timeout_seconds` to match or stay under your load balancer's idle timeout.
- The underlying `net_http_persistent` adapter holds at most `keep_alive_pool_size` sockets per origin (default `1`, which matches the per-`(thread, node)` cache above). The default of `1` is the safe choice for the vast majority of users — because we already cache one Faraday connection per `(thread, node)` and `Net::HTTP` is not thread-safe, a single socket per pool is all the adapter needs. Only raise this if you have a specific reason to keep additional sockets warm per origin (e.g. a non-standard concurrency model layered on top of this client); a larger pool will not increase request throughput on its own.
- `keep_alive_idle_timeout_seconds` and `keep_alive_pool_size` are only valid when `keep_alive_connections: true`; setting them otherwise raises `Typesense::Error::MissingConfiguration`.
- The option defaults to `false`, so upgrading the gem does not change behaviour until you opt in.

## Rails

If you're building with Rails, [typesense-rails](https://github.com/typesense/typesense-rails) builds on this client to index ActiveRecord, Sequel, and Mongoid models and search them from your models. Its [README](https://github.com/typesense/typesense-rails#readme) has the Gemfile line and the configuration options.

## Compatibility

| Typesense Server | typesense-ruby |
|------------------|----------------|
| \>= v30.0        | \>= v5.0.0     |
| \>= v28.0        | \>= v3.0.0     |
| \>= v0.25.0      | \>= v1.0.0     |
| \>= v0.23.0      | \>= v0.14.0    |
| \>= v0.21.0      | \>= v0.13.0    |
| \>= v0.20.0      | \>= v0.12.0    |
| \>= v0.19.0      | \>= v0.11.0    |
| \>= v0.18.0      | \>= v0.10.0    |
| \>= v0.17.0      | \>= v0.9.0     |
| \>= v0.16.0      | \>= v0.8.0     |
| \>= v0.15.0      | \>= v0.7.0     |
| \>= v0.12.1      | \>= v0.5.0     |
| \>= v0.12.0      | \>= v0.4.0     |
| <= v0.11         | <= v0.3.0      |

## Using Typesense with AI coding agents

Coding agents write better Typesense code when they read the current docs instead of relying on training data.

- Add this to your project's `AGENTS.md` (or `CLAUDE.md`, `.cursor/rules`, or your agent's equivalent):

  ```markdown
  This project uses Typesense through the typesense Ruby client (https://github.com/typesense/typesense-ruby).
  - Docs index for agents: https://typesense.org/docs/llms.txt
  - Ruby examples: on Typesense docs pages that have code samples, replace .html with .ruby.md, e.g. https://typesense.org/docs/latest/api/search.ruby.md
  - Use a search-only API key in any client-side code; keep the admin key on the server.
  ```

- If you use Typesense Cloud, connect your agent to the [Typesense Cloud MCP server](https://typesense.org/docs/guide/typesense-cloud/mcp-server.html) so it can create clusters and collections, import and search data, and manage API keys, within the permissions you grant when you connect it. In Claude Code, add the server:

  ```shell
  claude mcp add --transport http typesense-cloud https://cloud.typesense.org/mcp/v1
  ```

  Then open a new Claude Code session, run `/mcp`, select `typesense-cloud`, and choose Authenticate. The guide covers Codex, Cursor, VS Code, ChatGPT, and other MCP clients.

## Development

After checking out the repo, run `bin/setup` to install dependencies. Then, run `rake spec` to run the tests. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

To install this gem onto your local machine, run `bundle exec rake install`. 

### Releasing

To release a new version, update the version number in `version.rb`, and then run `bundle exec rake release`, which will create a git tag for the version, push git commits and tags, and push the `.gem` file to [rubygems.org](https://rubygems.org).

## Contributing

Bug reports and pull requests are welcome on GitHub at [typesense/typesense-ruby](https://github.com/typesense/typesense-ruby).
