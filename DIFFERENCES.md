# Differences from the original

Compared with `draft-johani-dnsop-transport-signaling-03` (2 November 2026).

| Change | Reason |
|:--|:--|
| oots is not specified here. Signals are ordinary RFC 9461 records that use `alpn`. | oots is transitional and will eventually be forgotten. The base specification needs to outlive it. |
| The original only accepts records that contain `oots`, and ignores other SvcParams. This text processes all records as RFC 9460 and RFC 9461 specify. | Matches other uses of `_dns` SVCB. RFC 9461 also makes `port` mandatory where it is present, so it can't be ignored. It answers the original's TODO about multiple records. |
| Examples use the nameserver name as the TargetName, not `.`. | In RFC 9460, `.` means the owner name of the SVCB record. For `_dns.ns1.example.net` that is a name with no addresses. |
| "OOTS" is no longer the name of the mechanism, its modes or its EDNS(0) option. The option is called DTS, the abbreviation used in the -02 version. | The name of a temporary mechanism shouldn't be left behind in the permanent one. |
| The nameserver is authenticated using the TargetName. Resolvers must attempt this, and use Do53 if it fails. DNSSEC is recommended for signals but not required, and the Security Considerations describe what is lost without it. | A nameserver can be known by many names, and its operator doesn't generally know them all. The operator does know the TargetName. Requiring it leads towards a world where nearly all queries are authenticated and encrypted. The original refers to RFC 8310 without saying which name to use, and allows connections to be used when authentication fails. |
| Fallback to Do53 uses the addresses of the nameserver name, never those of a different TargetName. | Do53 is what the resolver would have used without a signal. The TargetName might not be a Do53 server at all. |
| A resolver can have a policy of never using Do53, and return SERVFAIL instead. | An attacker can force fallback to Do53. A resolver acting for clients that want everything encrypted needs to be able to refuse. |
| Privacy Considerations, monitoring advice and general motivation are gone. | The document covers publishing and using signals. The wider aims belong elsewhere. |
| Rules are given for including signals in the additional section: whole RRSets only, with RRSIGs if signed, and never setting TC. | The original leaves this to implementations, and describes one method in an appendix. |
| An operator must add a transport before signaling it, and must stop signaling it before removing it. | Not covered in the original. |
| A resolver must not wait for one signal in order to obtain another. | Avoids circular dependencies between nameservers. Not covered in the original. |
| The acknowledgments no longer say that the idea of using SVCB SvcParams for transport signaling originated with DELEG. | `draft-rescorla-dprive-adox-latest-00` described SVCB records at `_dns.<nameserver name>` in February 2021. The first DELEG draft is from January 2024. |
| DELEG is mentioned only in the acknowledgments. | The original ranks signals found using DELEG above these. That seems like something for DELEG to specify. |

## Kept

* The two ways of obtaining a signal: direct queries, and an EDNS(0) option that asks for signals in additional data.
* Fallback to Do53, by default.
* No change to zones or to their parents.

## Open questions

1. **Authentication.** RFC 9461 section 8.1 says that clients MUST authenticate the server. RFC 9461 section 3 allows other documents to choose a different authentication name, but section 8.1 assumes that the name doesn't come from the SVCB record. Does this need a formal update to RFC 9461? Separately, this text doesn't say which trust anchors to use. Operators need to know which certificates resolvers will accept.
2. **The EDNS(0) option.** It is the only new protocol element left in this document. Would direct queries be enough, with the option in a document of its own?
3. **Bad certificates.** A resolver that implements RFC 9539 encrypts queries to a nameserver with no signal and any certificate, but uses Do53 for a nameserver with a signal and a bad certificate. Is that the right incentive?
4. **Do53.** This text says that nameservers must continue to accept Do53. The original allowed `do53:0`.
