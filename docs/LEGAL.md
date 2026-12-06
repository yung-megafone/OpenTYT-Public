# Legal notice and disclaimer

**Read this before you flash, key or transmit with OpenTYT.**

## 1. I am not a lawyer, and this is not legal advice

The author of this firmware is **not a lawyer**. Nothing in this document, the README, the manual or anywhere
else in this repository is legal advice, and none of it creates an attorney-client relationship. It is a good-faith
summary of what the author understands, written to help you ask better questions. It may be incomplete, wrong or
out of date. Laws and FCC rules change.

**If you have any question about whether you may lawfully use, build, share or transmit with this firmware,
consult a licensed attorney** (ideally one who practises communications or export law) **or ask the FCC.**

## 2. Scope: United States only

This document is written for a **United States audience**. It describes US federal law only and does not cover
state or local law. **Other countries have different rules, and they typically differ**, often stricter. In many
countries encrypted radio needs a specific licence or is banned outright, and importing, owning or using
cryptographic equipment may itself be regulated. If you are outside the US, find out what applies to you before
you use this firmware.

## 3. What the firmware is for, and what it does

OpenTYT is a fork of the OpenGD77 firmware for the **TYT MD-UV390 Plus 10 W**. It is a non-commercial
interoperability and experimentation project. It adds these voice-protection schemes to DMR:

| Mode | What it is |
| --- | --- |
| AES-256 | Strong encryption (256-bit key) |
| Enhanced Privacy (ARC4) | MotoTRBO-compatible 40-bit RC4-style encryption: weak by modern standards |

The intended use is on frequencies and services where encrypted or scrambled voice is **lawful for you**, for
example under a licence that permits it (see section 4.3). It is **not** meant to hide traffic on services that
prohibit it, and it does not make any such use lawful.

The firmware does not decrypt other people's traffic without the key, and it ships no keys.

## 4. US law that matters

Citations are to the Code of Federal Regulations (CFR) and the United States Code (U.S.C.). Read the current text
yourself; the links point to free copies.

### 4.1 Amateur radio: encryption is prohibited

Amateur stations may not transmit "messages encoded for the purpose of obscuring their meaning," with narrow
exceptions (for example, control signals to space stations). See
[47 CFR 97.113](https://www.law.cornell.edu/cfr/text/47/97.113), paragraph (a)(4). **Do not use any OpenTYT
encryption or scrambling mode on an amateur band.** Digital modes with published, publicly documented protocols
are allowed on the amateur bands; scrambling and encryption are not.

### 4.2 Personal radio services (FRS, GMRS, CB, MURS): do not use encryption or scrambling

The Personal Radio Services are in [47 CFR Part 95](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-95).
They include the Family Radio Service (FRS), the General Mobile Radio Service (GMRS), the Citizens Band (CB)
and the Multi-Use Radio Service (MURS).

- The general prohibitions in [47 CFR 95.333](https://www.law.cornell.edu/cfr/text/47/95.333) bar, among other
  things, use of a Personal Radio Service station in connection with an activity against federal, state or local
  law, and bar transmitting a false or deceptive communication.
- For **GMRS**, [47 CFR 95.1733](https://www.law.cornell.edu/cfr/text/47/95.1733)(a)(3) prohibits "coded messages
  or messages with hidden meanings" (the rule allows "10 codes"). Encrypted or scrambled voice is, in plain
  terms, a message with a hidden meaning.
- The author did **not** confirm the exact wording of the corresponding FRS, CB and MURS rules while writing this
  document. Do not read that as permission. These services are built around open, shared-channel communication
  with certified radios. Read the current Part 95 text for each service, and do not use encryption or scrambling
  on any of them unless an attorney or the FCC tells you it is permitted for your situation.
- Separately, these services use **certified, type-accepted radios** (see 4.4). A modified MD-UV390 is not one.

**Short version: do not transmit encrypted or scrambled voice on FRS, GMRS, CB or MURS, or on any other
service that is not authorized for it.**

### 4.3 Licensed commercial and public-safety use (Part 90 and others)

Encryption can be lawful where the licence or rules allow it, for example some Part 90 land mobile licences.
Even then there are conditions. As one example, [47 CFR 90.553](https://www.law.cornell.edu/cfr/text/47/90.553)
covers encryption in the 700 MHz public safety band: it is permitted, with exceptions (the nationwide calling
channels) and a requirement to be able to disable it, and it points to the AES standard for newer equipment.
Your own licence terms, the frequency coordinator and your agency's rules also apply. **Having a licence does not
automatically authorize encryption**; check the specific licence and service rules.

### 4.4 Equipment authorization and modified radios

Radios sold in the US are certified for the frequencies, power, emissions and uses stated in their FCC grant.
Rules on changes to certified equipment are in [47 CFR 2.1043](https://www.law.cornell.edu/cfr/text/47/2.1043):
certain changes to the modulator, power rating, or (for software-defined radios) modulation type or maximum power
need a new grant or a filing, while other software changes that do not affect RF emissions are treated more
leniently. Whether replacing a radio's firmware changes its certification status depends on the radio, the
change and the service you use it in. The author has **not** determined that a radio running OpenTYT is
compliant for any particular use. **You are responsible for operating only within your licence and the rules for
the service**, including power, bandwidth and emission limits. See also 47 CFR 2.944 (software-defined radios)
and the FCC's equipment authorization guidance. This is a good topic to raise with an attorney.

### 4.5 Intercepting other people's communications

Do not use this firmware or any key to intercept, decode, use or disclose communications that you are not
authorized to receive. Federal law restricts this: see
[47 U.S.C. 605](https://www.law.cornell.edu/uscode/text/47/605) and the Wiretap Act,
[18 U.S.C. 2511](https://www.law.cornell.edu/uscode/text/18/2511). Having a key someone gave you for a shared
system is a different situation from guessing or cracking one.

### 4.6 Export of encryption software

Cryptographic software can be subject to US export rules (the Export Administration Regulations, EAR). Open
source encryption code that is publicly available generally has a notification path under 15 CFR 742.15(b) and
related sections (an email notice to BIS and the NSA). The author makes **no claim** about whether this
repository has met that requirement or whether it applies to your situation. If you redistribute, mirror or
export the code or binaries, **ask an attorney** and check the BIS website.

## 5. The AMBE+2 voice codec

DMR voice needs the **AMBE+2 vocoder**. It is intellectual property of Digital Voice Systems, Inc. (DVSI), and is
covered by patents and copyright and distributed under licence.

- This repository **contains no AMBE+2 code and no TYT firmware.** The loader merges the vocoder at flash time
  from **TYT's MD-9600 V5 firmware, which you must supply yourself.** Without it, the loader flashes an FM-only
  build.
- **Whether using, copying or merging that vocoder is licensed or lawful for you is not something the author can
  tell you.** Ask an attorney. **Do not upload, share or redistribute the donor firmware or the merged image**
  with the vocoder inside. Do not send them with bug reports or pull requests.
- The firmware itself is not a substitute for any licence DVSI or TYT may require.

## 6. Licence of this software

OpenTYT inherits the OpenGD77 licence, a BSD-3-style licence with a **non-commercial** clause. Read
[`license.txt`](../license.txt). You may not sell the firmware or use it commercially. The desktop app is under
the MIT licence (see its directory). Third-party names, trademarks and product names (TYT, Motorola, MotoTRBO,
DVSI and others) belong to their owners. This project is not affiliated with or endorsed by them.

## 7. Your responsibilities

By building, flashing or using OpenTYT you accept that:

- You are solely responsible for knowing and following the laws and regulations that apply to you, and for
  holding any licence you need.
- You will not transmit encrypted or scrambled voice on amateur, FRS, GMRS, CB, MURS or any other service that
  does not authorize it.
- You will not use the firmware to interfere with, intercept or defeat other people's communications.
- You will not redistribute proprietary firmware or the AMBE+2 vocoder.
- You flash only to a supported radio (the 10 W MD-UV390 Plus) and accept the risk of damaging it.

## 8. No warranty; limitation of liability

THE SOFTWARE AND DOCUMENTATION ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NON-INFRINGEMENT. TO THE FULLEST EXTENT
PERMITTED BY LAW, THE AUTHORS AND CONTRIBUTORS ARE NOT LIABLE FOR ANY CLAIM, DAMAGES, FINES, PENALTIES OR OTHER
LIABILITY, WHETHER IN CONTRACT, TORT OR OTHERWISE, ARISING FROM THE SOFTWARE, ITS USE, OR ANY VIOLATION OF LAW
BY ANY USER. The encryption modes are not guaranteed to be secure; ARC4 and the TYT modes in particular are weak,
and no mode should be relied on to protect life-safety or highly sensitive information.

## 9. Sources

- [47 CFR 97.113](https://www.law.cornell.edu/cfr/text/47/97.113) (amateur prohibited transmissions)
- [47 CFR 95.333](https://www.law.cornell.edu/cfr/text/47/95.333) and
  [95.1733](https://www.law.cornell.edu/cfr/text/47/95.1733) (personal radio services, GMRS)
- [47 CFR 90.553](https://www.law.cornell.edu/cfr/text/47/90.553) (700 MHz public safety encryption)
- [47 CFR 2.1043](https://www.law.cornell.edu/cfr/text/47/2.1043) (changes to certified equipment)
- [47 U.S.C. 605](https://www.law.cornell.edu/uscode/text/47/605) and
  [18 U.S.C. 2511](https://www.law.cornell.edu/uscode/text/18/2511) (interception)
- 15 CFR 742.15(b) (encryption source code under the EAR)

*Last reviewed: December 2026. Rules change: verify against the current official text.*
