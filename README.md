[![Enzo Retamiro — Systems, networks and automation](assets/header.svg)](https://retamiro.com/)

I work in IT support and manage hosting, DNS and deployments for small businesses at [Marl Works](https://marl.works/). I build tools in Go and Python to catch problems that are easy to miss in a routine check.

I’m looking for infrastructure and cloud operations roles in Europe. I speak English, Spanish and Portuguese.

[Portfolio](https://retamiro.com/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/enzo-ryan/) &nbsp;·&nbsp; [Contact](https://retamiro.com/#contact)

## Infrastructure projects

### [ReVault](https://github.com/EnzoRetamiro/revault) &nbsp; [![Recovery tests](https://github.com/EnzoRetamiro/revault/actions/workflows/ci.yml/badge.svg)](https://github.com/EnzoRetamiro/revault/actions/workflows/ci.yml)

What would you check after PostgreSQL says a restore succeeded? In my test shop, an order and its payment agree down to the cent. Both are wrong. Recalculating the total from the line items catches it.

I built ReVault in Go to restore PostgreSQL backups in isolated Docker containers and run read-only SQL checks. It reports which checks failed and how long each stage took.

[Try the one-cent failure](https://github.com/EnzoRetamiro/revault#run-both-drills) &nbsp;·&nbsp; [11 recovery scenarios](https://github.com/EnzoRetamiro/revault/blob/main/docs/testing.md#scenario-matrix) &nbsp;·&nbsp; [Benchmark with one million orders](https://github.com/EnzoRetamiro/revault/blob/main/docs/benchmarks.md)

### [Site Preflight](https://github.com/EnzoRetamiro/site-preflight) &nbsp; [![Tests](https://github.com/EnzoRetamiro/site-preflight/actions/workflows/tests.yml/badge.svg)](https://github.com/EnzoRetamiro/site-preflight/actions/workflows/tests.yml)

An image called `Logo.svg` can load as `logo.svg` on Windows and disappear after a Linux deployment. I built this offline Python tool to flag case mismatches, broken local links and missing page metadata. It points to the file and line to fix.

[Quick start](https://github.com/EnzoRetamiro/site-preflight#try-it-locally) &nbsp;·&nbsp; [Source](https://github.com/EnzoRetamiro/site-preflight/blob/main/preflight.py) &nbsp;·&nbsp; [Test cases](https://github.com/EnzoRetamiro/site-preflight/blob/main/test_preflight.py)

## Other work

| Project | What I built |
| --- | --- |
| [Marl Works](https://marl.works/) | A Python build that turns shared templates into a multilingual site and checks links and search metadata before deployment. |
| [Artes BK](https://artesbk.es/) | A quote calculator for an events business in Galicia. Customers choose services, see the price and send their selection via WhatsApp. |
| [Shift calculator](https://retamiro.com/#shift) | An offline Android app using React Native, TypeScript and SQLite. The browser demo shows how it handles overnight shifts and breaks. |
