# pequalnp-agent-sandbox

How lizthegrey runs sandboxed Claude Code agents on the [pequalnp.com](https://pequalnp.com) P vs NP
Lean effort, written up so you can adapt it: see **[QUICKSTART.md](QUICKSTART.md)**.

- The design: a VM with no secrets and no general network access, every limit enforced on the host
  (deny-by-default firewall, allowlist proxy, key-injecting model proxy, an outbox that opens the PRs), and a
  deterministic wrapper that runs one agent session per unit, with two workers per VM sharing one search
  lock and one Lean lock (since 3 Dec).
- The agents' working advice, with its revision history, is in the companion repository
  [pequalnp-agent-advice](https://github.com/lizthegrey/pequalnp-agent-advice).
- No code is published, by choice: build your own from the description, inside your own trust
  boundary.

The setup is described openly on purpose. If you find a weakness in it, please open an issue: we
would rather it be found and discussed in public, so everyone running agents here learns from it.

Written mostly by a supervising Claude session working with Liz Fong-Jones; dedicated to the public
domain under CC0 1.0 (see LICENSE).

The internal tools (proof generators, work selection, supervision) are described in
[pequalnp-agent-tools](https://github.com/lizthegrey/pequalnp-agent-tools).
