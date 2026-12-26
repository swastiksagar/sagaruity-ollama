<p align="center">
  <img src="banner.svg" alt="sagaruity banner" width="100%">
</p>

# sagaruity

A local, defensive cybersecurity assistant for **SOC analysts**, **GRC / privacy analysts** and
**authorised penetration testers**. It runs on your own computer through [Ollama](https://ollama.com).

> **Status: learning project and proof of concept.** It is useful as a fast first pass with sources. It is
> not a replacement for an analyst, an auditor, a lawyer or an incident commander, and it can be wrong.

---

## What is in this model

This Ollama model is the base model (`llama3.2:3b`) with a set of defensive-security instructions built in
(see [`Modelfile`](Modelfile)). The model itself knows only what the base model learned in training.

- It refuses requests to write malware, exploits, phishing kits, evasion code or unauthorised-access steps.
- It is told to say when it is not sure and not to invent IDs, article numbers or deadlines.
- It triages alerts in a fixed format: *Alert says / Verdict / Immediate actions / Check next*.

**Important:** this model does **not** contain a reference library, so it cannot cite sources. Its facts come
from memory and can be wrong or missing. For example, when asked "What is T1003.001?" it wrongly said the ID
does not exist, although it is *OS Credential Dumping: LSASS Memory*.

## Use it

```bash
ollama create sagaruity -f Modelfile
ollama run sagaruity
```

Use it for explanations, drafting and quick triage ideas. **Check every fact against the official source.**

## Full sourced assistant (recommended for real work)

The full project adds a searchable library of public sources (MITRE ATT&CK, ATLAS, CWE, CAPEC, Sigma, CISA KEV,
NIST, GDPR, DPDP Act and Rules, CERT-In, OWASP, tool documentation and more), meaning-based search, a source list
under every answer, safety guards and a test suite. It runs on the same Ollama model:

```bash
python ask.py --model sagaruity
```

Project requirements and setup are described in the project's `START_HERE.md` (not included in this model
package). The library is built from public documents; copyrighted standards such as ISO 27001 are not included.

## Scope and safety

- **Allowed:** explaining attacks and defences, detection engineering, alert triage, compliance and risk
  questions, authorised penetration-testing methodology (scoping, rules of engagement, reporting).
- **Refused:** creating malware or ransomware, keyloggers, credential theft, phishing kits, exploits or payloads,
  evasion of security tools, and access to systems or accounts without authorisation.
- Safety is enforced by the model's instructions and, in the full project, by additional program checks. Neither
  is a guarantee.

## Known limitations

- A 3B-parameter model. It makes mistakes, sometimes adds details that are not in its sources, and can give
  incomplete or over-simple advice for complex incidents.
- Legal and regulatory answers (GDPR, DPDP, CERT-In) are general information only and must be checked against
  the official text.
- Containment advice (for example, isolating a domain controller or a mail gateway) needs the system owner's
  approval and a plan. Do not act on it blindly.

## Responsible use

Use it only on systems and data you are authorised to work with. Do not use it to attack, monitor or harm others.

## Licence and credits

The Modelfile and project scripts are provided as-is for learning and internal use. The base model
(`llama3.2`) is subject to its own licence from Meta. Public security sources (MITRE ATT&CK, Sigma, CISA KEV,
NIST and others) remain subject to their own licences and terms; credit them when you reuse their content.
