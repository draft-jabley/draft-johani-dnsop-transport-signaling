<!-- regenerate: off (warning and background added by hand) -->

# Authoritative DNS Transport Signaling

> [!WARNING]
> **This is an unaffiliated side-project.** It is not the real [draft-johani-dnsop-transport-signaling](https://github.com/johanix/draft-johani-dnsop-transport-signaling), and it is not a revision of it. It was written by Joe Abley and has **not yet been discussed with the anarchic collective** that wrote the original.
>
> The original authors are listed as authors because this text is derived from their work. They have not reviewed it, and should not be assumed to agree with any of it.
>
> **Do not submit this to the datatracker.** It has the same name as the original draft, so a submission would appear as a new version of it.

## Background

How operators of authoritative nameservers use SVCB records at `_dns` names to publish the encrypted transports that they accept, and how resolvers obtain and use those records.

* [Editor's copy](https://draft-jabley.github.io/draft-johani-dnsop-transport-signaling/draft-johani-dnsop-transport-signaling.html)
* [Source](draft-johani-dnsop-transport-signaling.md)
* [Differences from the original](DIFFERENCES.md), with reasons
* [The companion draft](https://github.com/draft-jabley/draft-johani-dnsop-svcb-oots)

The plan is to present both drafts to the original authors, and then to merge them with the originals, replace the originals, or throw these away.

## Contributing

See the
[guidelines for contributions](https://github.com/draft-jabley/draft-johani-dnsop-transport-signaling/blob/main/CONTRIBUTING.md).

## Command Line Usage

Formatted text and HTML versions of the draft can be built using `make`.

```sh
$ make
```

Command line usage requires that you have the necessary software installed.  See
[the instructions](https://github.com/martinthomson/i-d-template/blob/main/doc/SETUP.md).

The GitHub workflow that builds the editor's copy is the usual one for this
template. The workflow that submits tagged versions to the datatracker has been
left out on purpose. Do not add it.
