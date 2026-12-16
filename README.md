# Mohammed Huzaif Fahad

Software engineer in Bengaluru with 4 years in production, all at Codewave. I work on Go backend and infrastructure for a GPU cloud's control plane, and on production support, billing and the Go backend for Packet AI, a GPU cloud built on it.

## What I've built

- Cut VM provisioning from about 80 s to 20–30 s by writing only the image's real data at create and moving vDisk zeroing to deletion.
- Owned the MariaDB-to-DQLite (Raft) migration, now in production use. The proof of concept showed no data loss under quorum loss and failover.
- Built control-plane high availability with etcd leader election and quorum-guarded DQLite membership, then led the follow-on work that cut control-plane VM failover from about 4–6 minutes to 1.5–2 minutes.
- Wrote Go storage orchestration over MD RAID with automatic repair of failed replicas, multi-node KVM clustering, and moved metrics from RRD to Prometheus.
- Before that: Flutter intern at 18, then mobile team lead.

Most of this is client work in private repositories, so this profile shows less than I've shipped. The details are on [huzaif.space](https://huzaif.space).

In public: [raft-kv](https://github.com/huzaif-fahad/raft-kv), a small Raft-replicated key-value store with a failover demo, and [healthd](https://github.com/huzaif-fahad/healthd), a health-check daemon that exports Prometheus metrics.

Open source: [CodeScout](https://github.com/getcodescout/code_scout/pull/3), a self-hosted logging tool for Flutter. I did design work with its author and had a fix to log search merged.

## Open to

Software, backend, infrastructure, platform and technical program management roles. Remote with EU/US overlap, or in Bengaluru.

## Contact

[hello@huzaif.space](mailto:hello@huzaif.space) · [LinkedIn](https://linkedin.com/in/huxaif) · [huzaif.space](https://huzaif.space)
