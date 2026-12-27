---
title: "Authoritative DNS Transport Signaling"
abbrev: "DNS Transport Signaling"
category: std

docname: draft-johani-dnsop-transport-signaling-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - dns
 - svcb
 - transport

author:
 -
    fullname: Johan Stenstam
    organization: The Swedish Internet Foundation
    country: Sweden
    email: johan.stenstam@internetstiftelsen.se
 -
    fullname: Leon Fernandez
    organization: The Swedish Internet Foundation
    country: Sweden
    email: leon.fernandez@internetstiftelsen.se
 -
    fullname: Erik Bergström
    organization: The Swedish Internet Foundation
    country: Sweden
    email: erik.bergstrom@internetstiftelsen.se
 -
    fullname: Philip Homburg
    organization: NLnet Labs
    country: Netherlands
    email: philip@nlnetlabs.nl
 -
    fullname: Sara Dickinson
    organization: Sinodun IT
    country: United Kingdom
    email: sara@sinodun.com
 -
    fullname: Joe Abley
    organization: Cloudflare
    email: jabley@cloudflare.com

normative:

informative:
  I-D.johani-dnsop-svcb-oots:
    title: "An SVCB Service Parameter for Opportunistic Operator-led Transport Signaling (oots)"
    author:
      - fullname: Johan Stenstam
      - fullname: Philip Homburg
      - fullname: Joe Abley
    date: 2026-12
    target: https://github.com/draft-jabley/draft-johani-dnsop-svcb-oots
    refcontent: "Unaffiliated side-project, not the Internet-Draft of the same name"

--- abstract

Operators of authoritative DNS servers can offer DNS service over
encrypted transports as well as over UDP and TCP. This document
describes how an operator uses SVCB records to publish the encrypted
transports that a nameserver accepts, and how a recursive resolver
obtains and uses those records.

--- note_Unaffiliated_Side_Project

This text is an unaffiliated side-project by Joe Abley. It is not a
revision of the Internet-Draft of the same name, and it has not yet
been discussed with the anarchic collective that wrote that draft. The
other authors are listed because this text is derived from their work.
They have not reviewed it, and should not be assumed to agree with it.
It has not been submitted to the IETF.

--- middle

# Introduction {#intro}

Recursive resolvers send queries to authoritative nameservers over UDP
and TCP port 53. DNS over TLS (DoT) {{!RFC7858}}, DNS over HTTPS (DoH)
{{!RFC8484}} and DNS over QUIC (DoQ) {{!RFC9250}} can also be used, but a
resolver needs to know which of them a nameserver accepts.

{{!RFC9461}} specifies how SVCB records {{!RFC9460}} describe the
transports accepted by a DNS server that is identified by name. It
applies to DNS servers in general, and leaves the details of particular
uses to other documents. This document specifies its use for
authoritative nameservers, which are identified by name in NS records.

The records describe a nameserver, not the zones that it serves. A
single SVCB RRSet is sufficient for every zone served by a nameserver,
and no change is needed to those zones or to their parents.

A resolver can also discover encrypted transports by trying them, as
described in {{?RFC9539}}. The mechanism in this document allows the
operator of a nameserver to say which transports are available, so that a
resolver does not have to guess.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

DNS terminology is used as described in {{!RFC9499}}. SVCB terminology,
including AliasMode, ServiceMode, SvcPriority, TargetName and SvcParam, is
used as described in {{!RFC9460}}.

Nameserver name:
: The name of an authoritative nameserver, as it appears in the RDATA of
  an NS record.

Do53:
: DNS over UDP or TCP, on port 53, without encryption.

Signal:
: The SVCB RRSet that describes the transports accepted by a nameserver,
  published as described in {{publishing}}.

# Publishing a Signal {#publishing}

## Owner Name

A signal is published at the name formed by adding the label "_dns" to the
front of the nameserver name, as specified in {{Section 3 of RFC9461}}. For
example, the signal for the nameserver ns1.example.net is published at
_dns.ns1.example.net.

## Contents

The contents of a signal are as specified in {{RFC9461}}. The "alpn"
SvcParam lists the encrypted transports that the nameserver accepts. For
example, a nameserver that accepts DoT and DoQ on their default ports has
the following signal:

~~~ dns-rr
_dns.ns1.example.net. 3600 IN SVCB 1 ns1.example.net. alpn=dot,doq
~~~

The TargetName is the name whose addresses are used to connect, which is usually
the nameserver name. A TargetName of "." is not useful here. It refers to the
owner name of the SVCB record ({{Section 2.5.2 of RFC9460}}), which begins with
"_dns" and does not normally have address records.

The TargetName is also the name that resolvers use to authenticate the nameserver
({{authentication}}). A nameserver MUST present a certificate that is valid for the
TargetName. Resolvers will otherwise behave as if the connection had failed.

A nameserver known by more than one name needs a signal for each of them.
AliasMode allows all of them to refer to a signal maintained in one place.
In this example, the operator of example.org uses names in its own zone
for nameservers operated by example.net:

~~~ dns-rr
_dns.ns1.example.org. 3600 IN SVCB 0 _dns.ns1.example.net.
~~~

A signal MUST list only transports that are available at every address of
the TargetName.

A signal cannot indicate that Do53 is unavailable. A nameserver MUST
continue to accept queries over Do53.

## Adding and Removing Transports

An operator MUST make a transport available at a nameserver before
including it in the nameserver's signal. Before making a transport
unavailable, an operator MUST remove it from the signal, and wait for the
previous signal to expire from caches.

## DNSSEC

Signing the zone that contains a signal is a good idea, because it allows a
validating resolver to detect a signal that has been modified. It is not
required. Operators can publish signals in unsigned zones, and resolvers can use
signals that have not been validated.

# Obtaining a Signal {#obtaining}

A resolver MAY obtain a signal by sending a query for it
({{probe}}), by asking for it to be included in the responses to other
queries ({{passive}}), or both. Which of them to use, and when, is a matter
for local policy.

## Direct Queries {#probe}

A resolver obtains the signal for a nameserver by resolving its owner
name with QTYPE=SVCB, following the procedure in {{Section 3 of RFC9460}}.

The resolver might need to send this query to the nameserver that the signal
describes, or to resolve the names of other nameservers that have signals of
their own. To avoid circular dependencies, a resolver MUST NOT wait for one
signal in order to obtain another.

A resolver SHOULD NOT delay other queries to a nameserver while obtaining
its signal.

## Signals in Additional Data {#passive}

### The DTS Option

The DNS Transport Signaling (DTS) EDNS(0) option {{!RFC6891}} asks an
authoritative nameserver to include signals in the additional section of
its response. It has the OPTION-CODE TBD, and has no OPTION-DATA:
OPTION-LENGTH MUST be 0.

A resolver MAY include the DTS option in a query sent to an authoritative
nameserver. A resolver SHOULD omit it when it already has the signals that
it needs.

### Including Signals in Responses

A nameserver that receives a query with the DTS option, and that is
authoritative for the zone containing the QNAME, SHOULD include in the
additional section the signal for each nameserver in the apex NS RRSet of
that zone for which it has the data. If the signal is in AliasMode, the
nameserver SHOULD also include the SVCB RRSet at the TargetName, if it has the
data.

Signals are included subject to the following:

* An SVCB RRSet is either included completely or not at all.

* If the SVCB RRSet is signed and the query had the DO bit set, the RRSIG
  records that cover it are also included. If they do not fit, the SVCB RRSet
  is omitted.

* The TC bit MUST NOT be set because a signal was omitted.

A nameserver SHOULD NOT include signals in the response to a query without the
DTS option, except where another specification calls for it, such as in the
response to a query for an SVCB record ({{Section 4.1 of RFC9460}}).

### Using Signals from Responses

A resolver uses an SVCB RRSet from the additional section of a response as
a signal only if

* the query included the DTS option, and

* the owner name of the RRSet is the signal name for a nameserver of the
  zone that the response came from, or is the TargetName of an AliasMode
  record at such a name.

The resolver MUST ignore any other SVCB RRSet in the additional section for
the purposes of this document.

A signal obtained from the additional section and not validated using DNSSEC
MUST NOT be used for any purpose other than selecting a transport. In
particular, it is not returned in answers to other queries
({{Section 5.4.1 of ?RFC2181}}).

# Using a Signal {#using}

## Processing SVCB Records

A resolver processes a signal as specified in {{Section 3 of RFC9460}} and in
{{RFC9461}}. As described in {{Section 4.1 of RFC9461}}, a resolver ignores
a ServiceMode record that has no "alpn" SvcParam, unless it recognizes
another SvcParam in the record that indicates a supported protocol. Other
specifications can use this to extend a signal without affecting resolvers
that do not support the extension.

If a resolver has more than one signal for the same nameserver, one that has
been validated using DNSSEC takes precedence over one that has not.

If a resolver has validated a signal and found it to be bogus, it MUST
ignore it.

## Selecting a Transport

A resolver with a signal for a nameserver MAY send queries to that nameserver
using any transport that the signal lists. Whether to do so, and which
transport to prefer, are matters for local policy.

The records in a signal do not affect the choice of nameserver from a zone's
NS RRSet.

## Fallback to Do53 {#fallback}

Except as described in {{strict}}, a resolver that uses signals is SVCB-optional, as
defined in {{Section 3 of RFC9460}}. If there is no signal, if the signal cannot be
obtained for any reason, or if a connection using a transport listed in the
signal fails, the resolver MUST fall back to Do53. Failure to authenticate the
nameserver is a connection failure ({{authentication}}).

Queries sent using Do53 are sent to the addresses of the nameserver name, as they
would be if there were no signal. They MUST NOT be sent to the addresses of a
different TargetName. For example, if the signal for ns1.example.com has a TargetName
of doh.example.net, and doh.example.net cannot be authenticated, the resolver sends
its queries to ns1.example.com.

This is different from the general advice in {{Section 3.1 of RFC9460}} and
{{Section 8.2 of RFC9461}}, which is intended for clients that can treat
failure to use an encrypted transport as failure to reach the service.
{{Section 8.2 of RFC9461}} allows other specifications to make this change.

A resolver SHOULD remember that a transport has failed at a nameserver
address, and SHOULD NOT try it again at that address for a period of time
chosen by local policy. {{Section 4 of RFC9539}} describes one way to do
this.

## Resolvers That Require Encryption {#strict}

A resolver MAY have a local policy, for all of its clients or for some of them, that
queries are only sent over transports that are encrypted and authenticated. Such a
resolver does not fall back to Do53. If it cannot send a query to any of a zone's
nameservers in accordance with the policy, it responds to its client with SERVFAIL.

How a client asks for this treatment is outside the scope of this document.

## Server Authentication {#authentication}

The authentication name of a nameserver is the TargetName of the ServiceMode record
that the resolver is using. {{Section 3 of RFC9461}} uses the service name,
which here would be the nameserver name, unless otherwise specified. This document
specifies otherwise.

The nameserver name is chosen by whoever publishes the NS record. Many different
names can refer to the same nameserver, and its operator does not generally know
what they all are, so a nameserver cannot be expected to present a certificate that
is valid for all of them. Signals for all of those names can lead to the same
TargetName, which the operator does know.

DNSSEC is not required in order to authenticate a nameserver in this way. If the
signal has not been validated, however, the TargetName might have been supplied by
an attacker ({{security}}).

The names of a zone's nameservers often come from a referral that is not
protected by DNSSEC. Even successful authentication of a nameserver
therefore does not show that the nameserver is authoritative for the zone
({{Section 6 of RFC9461}}).

As required by {{Section 8.1 of RFC9461}}, a resolver that connects to a nameserver
using a transport listed in a signal MUST attempt to authenticate the nameserver,
and MUST NOT send queries over the connection until it has succeeded. It MUST treat
failure to authenticate the nameserver as a connection failure ({{fallback}}).

This is different from {{RFC9539}}, in which resolvers accept any certificate. There,
the resolver is guessing that an encrypted transport is available. Here, the
operator has said that it is, and can be expected to have configured it correctly.

This document does not specify which trust anchors a resolver uses.

## Connection Reuse

Establishing an encrypted connection costs more than sending a query over
one. Resolvers SHOULD reuse connections, as described in
{{Section 6.2.1 of ?RFC7766}}, {{Section 3.4 of RFC7858}} and
{{Section 5.5 of RFC9250}}.

# Operational Considerations

A nameserver operator has no control over how many resolvers use a signal, or
how quickly they begin to do so. Operators should expect the number of
encrypted connections to increase soon after a signal is published, and might
choose to begin with a subset of their nameservers.
{{I-D.johani-dnsop-svcb-oots}} describes a transitional mechanism that allows
an operator to increase the use of encrypted transports gradually.

Including signals in additional data makes responses larger. This affects
only responses to queries with the DTS option, and nameservers can omit
signals that do not fit ({{passive}}).

# Security Considerations {#security}

An attacker that can modify responses to a resolver can remove, replace or
forge a signal that is not protected by DNSSEC, and can remove one that is
from the additional section of a response.

Removing a signal, or replacing it with one that lists transports that do not
work, causes the resolver to use Do53, as it would have done without this
document, unless it requires encryption ({{strict}}).

A forged signal might direct queries to a different TargetName, address or
port. An attacker able to forge a signal can usually forge the address records
of the nameserver too, and so gains little. {{Section 4.2 of RFC9461}}
describes attacks that use the "port" SvcParam, and restrictions on its use
that limit them.

An attacker that can interfere with a connection can cause authentication to fail,
and so cause the resolver to send its queries over Do53, where they can be read by
anybody on the path. Accepting the connection without authentication would hide the
queries from passive observers, but not from the attacker. A resolver that requires
encryption is not affected in this way ({{strict}}), but the attacker can prevent it
from resolving names.

If a signal is not protected by DNSSEC, an attacker can also replace the TargetName
with a name for which it has a valid certificate. Successful authentication then
shows only that the resolver has connected to the server named in the signal that
it received. {{Section 8.1 of RFC9461}} avoids this by using an authentication name
that does not come from an SVCB record, which is not practical here
({{authentication}}).

The answers that a resolver receives are protected by DNSSEC, where it is
used, in the same way over any transport.

# IANA Considerations

IANA is requested to add the following entry to the "DNS EDNS0 Option Codes
(OPT)" registry in the "Domain Name System (DNS) Parameters" registry group:

| Value | Name | Status | Reference |
|:------|:-----|:-------|:----------|
| TBD | DTS | Standard | this document |

The use of the "_dns" node name with SVCB records is already registered, by
{{RFC9461}}.

--- back

# Acknowledgments
{:numbered="false"}

This text is derived from an earlier version of this document, written by the
other authors, who acknowledged the participants of the DELEG Working Group, Peter
Thomassen, Christian Elmerot, John Todd, Peter Koch, Willem Toorop and
Peter van Dijk.

The idea of using SVCB records at "_dns" names to signal the transports accepted by
authoritative nameservers appeared in 2021 in
{{?I-D.rescorla-dprive-adox-latest}}, by Tommy Pauly, Eric Rescorla, David Schinazi
and Christopher A. Wood. That document took a different approach to deployment and
operations. DELEG {{?I-D.ietf-deleg}} also uses SvcParams to describe nameservers.

This version was prepared by Joe Abley with the help of an AI tool. Claude Code
(Claude Opus 5.6, Anthropic) was used to explore ideas, to research prior work,
to check statements about other documents and IANA registries, to check the
document for internal consistency, and to draft and edit text. It is difficult
to assess precisely how much each contributed.
