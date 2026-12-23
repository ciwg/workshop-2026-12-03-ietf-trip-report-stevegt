<style>
.remark-slide-content { font-size: 23px; padding: 1.3em 1.8em; }
.remark-slide-content h1 { font-size: 2.25em; }
.remark-slide-content h2 { margin-bottom: 0.45em; }
.subtitle { color: #555; font-size: 1.25em; }
.thesis { border-left: 0.22em solid #f2b134; font-size: 1.12em; margin: 0.55em 0 0.8em; padding: 0.25em 0.7em; }
.debate { background: #fff6e8; border: 1px solid #d6a44b; font-size: 0.76em; margin-top: 0.7em; padding: 0.42em 0.62em; }
.sources { bottom: 1.2em; color: #555; font-size: 0.52em; left: 3.4em; line-height: 1.45; position: absolute; right: 3.4em; }
.flow { align-items: stretch; display: flex; gap: 0.22em; margin-top: 1.15em; }
.flow-step { align-items: center; background: #edf3f8; border: 1px solid #8aa5ba; display: flex; flex: 1; flex-direction: column; font-size: 0.72em; justify-content: center; min-height: 5.2em; padding: 0.35em; text-align: center; }
.flow-arrow { align-items: center; color: #555; display: flex; font-size: 1.2em; }
.small { font-size: 0.75em; }
.takeaways { font-size: 1.12em; line-height: 1.5; }
</style>

class: center, middle

# IETF 127
## A Community Systems trip report

<div class="subtitle">Eleven topics from the meeting, with technical references and open questions</div>

Steve Traugott<br>
Community Systems Working Group · December 3, 2026

<div class="sources">
San Francisco · November 14–20, 2026 ·
<a href="https://www.ietf.org/meeting/127/">meeting overview</a> ·
<a href="https://datatracker.ietf.org/meeting/127/agenda/">full agenda</a>
</div>


<!-- workslides-metadata
meeting_context:
  source_type: mcp
  source_name: mcp-503-cswg-workshop-status
-->

???
This is a trip report from IETF 127 in San Francisco. I am not trying to
summarize the whole meeting. I selected eleven topics related to the standards
process, authorization, reference integrity, network architecture, automated
clients, and AI-assisted IETF work.

Each topic is about five minutes. The links at the bottom of every slide go to
the actual IETF presentation and, where useful, the Internet-Draft. The first
three slides explain publication, HotRFC, and the IRTF research process; the
remaining slides are examples from my notes.

---

## 1 · IETF publication path (simplified)

<div class="thesis">I used this simplified IETF-stream path to orient the rest of my report; dispatch is optional, and other RFC streams use different review paths.</div>

<div class="flow">
  <div class="flow-step"><strong>Internet-Draft</strong></div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><strong>Dispatch</strong><br><span class="small">when routing is unclear</span></div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><strong>Working Group</strong><br><span class="small">adopt + iterate</span></div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><strong>IESG</strong><br><span class="small">review + approve</span></div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><strong>RFC editors</strong><br><span class="small">edit + verify</span></div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><strong>RFC ####</strong></div>
</div>

- An Internet-Draft has no formal standing and expires unless an author revises it.
- A dispatch group can identify a venue when the correct working group is unclear.
- Working-group adoption, IETF review, and RFC Editor processing precede publication.

<div class="debate"><strong>Discussion I heard:</strong> Participants disagreed about whether AI-assisted draft production justifies pre-submission review, author limits, or reviewer requirements.</div>

<div class="sources">
Slides:
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-newparticipant-sessa-new-participant-program-session-3-the-standards-process-00">The Standards Process</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-newparticipant-sessb-new-participant-program-session-5-internet-drafts-and-rfcs-00">Internet-Drafts and RFCs</a> ·
<a href="https://datatracker.ietf.org/meeting/127/session/dispatch/">IETF 127 DISPATCH</a> ·
<a href="https://www.rfc-editor.org/rfc/rfc7282.html">RFC 7282: Rough Consensus</a> ·
<a href="https://mailarchive.ietf.org/arch/msg/ai-in-standards/CfXRESskIqr39U0IZX2GX5I5HPI/">when to write a draft</a>
</div>

???
I use this deliberately simplified path for the rest of the talk.

An author starts with an Internet-Draft. Anyone can publish one, and it expires
unless it is revised. A draft is a proposal, not an RFC and not an IETF
position.

If the right home is unclear, an area dispatch group can help route the work.
Dispatch is optional. Existing working groups often receive drafts directly,
and the IETF also has other publication streams. In DISPATCH I heard
participants ask whether an existing group owned the work and whether the next
step should be mailing-list discussion, a BoF, a small new working group, or
additional problem definition.

A working group may adopt the draft. Adoption moves ownership to the group;
it does not mean the text is finished. The group iterates, implements, argues,
and looks for rough consensus. My notes say the chat was active enough that
consensus sometimes appeared there while the presenter was still speaking.
The durable result still has to reach the mailing list.

For the common IETF standards-track path, working-group review is followed by
IETF Last Call and IESG evaluation. Approval then sends the document to the RFC
Production Center. Editors work with the authors on clarity, consistency, and
publication details. At publication it receives an RFC number. That numbered
artifact does not change in place; later corrections and replacement RFCs
preserve the history.

I recorded four recommendations from DISPATCH: discuss the idea before seeking
adoption, narrow the proposal, cite prior work, and ask a specific venue
question.

That advice has become controversial as AI lowers the cost of producing a
plausible draft. In the ai-in-standards discussion, some participants proposed
more pre-draft conversation, review ratios, or a clearer progression through
HotRFC and dispatch. Others pointed out the chicken-and-egg problem: without a
draft, it can be hard to recruit reviewers or show that an idea is concrete.
The review-ratio idea immediately raised its own Sybil and AI-generated-review
problems. Document intake and review therefore allocate limited participant
time, and the IETF has not agreed on additional controls.

---

## 2 · HotRFC format and selected talks

<div class="thesis">I used HotRFC to identify proposals, related drafts, and follow-up venues before the working sessions began.</div>

- Each speaker had four minutes and the session did not include questions.
- Talks covered proposed standards work, research, implementation results, and problem statements.
- A HotRFC talk does not indicate adoption or consensus; discussion continues elsewhere.

**Talks I followed:**
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-hotrfc-sessa-02-agent-to-agent-trust-identity-and-verifiable-provenance-00">agent provenance</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-hotrfc-sessa-homa-00">Homa</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-hotrfc-sessa-discovery-of-llm-api-services-in-local-networks-00">local LLM discovery</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-hotrfc-sessa-auditsjson-automated-discovery-of-audit-reports-00">audits.json</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-hotrfc-sessa-rules-as-code-for-ai-agents-00">Rules as Code</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-hotrfc-sessa-one-suite-n-verifiers-00">OpenA2A runtime checks</a>

<div class="debate"><strong>Discussion I heard:</strong> Some participants wanted problem discussion before a <code>-00</code> draft; others said a draft makes technical review concrete. HotRFC itself provides no time for that review.</div>

<div class="sources">
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-hotrfc-sessa-chair-slides-00">IETF 127 HotRFC chair deck</a> ·
<a href="https://datatracker.ietf.org/meeting/127/session/hotrfc/">session and individual slide decks</a> ·
<a href="https://datatracker.ietf.org/group/hotrfc/about/">format and goals</a> ·
<a href="https://mailarchive.ietf.org/arch/msg/ai-in-standards/CfXRESskIqr39U0IZX2GX5I5HPI/">draft-intake discussion</a>
</div>

???
HotRFC expands to Request For Conversation. The session does not adopt work or
measure consensus. Each speaker receives four minutes, and the agenda does not
include questions after each talk.

I used the session to identify related work, relevant participants, drafts,
mailing lists, side meetings, and candidate IETF or IRTF venues. Speakers
provided contact information or another place for follow-up discussion.

My HotRFC notes cover agent-to-agent
provenance to a message-oriented alternative to TCP, post-quantum DNSSEC,
reverse traceroute, local discovery of LLM APIs, machine-discoverable audit
reports, Rules as Code, OpenA2A confinement, a distributed operating system,
and origin attribution.

Several topics later in this report appeared first in this session. I placed
this slide after the publication-process slide because HotRFC gives authors a
way to identify collaborators and venues before requesting adoption.

I heard two positions about document intake. Some participants wanted authors
to discuss problems and use cases before posting an AI-assisted draft. Others
said a draft supplies enough detail for technical review. HotRFC can establish
contacts, but its four-minute format cannot evaluate a technical claim.

My presentation-design note from the session was: put the
draft and presenter's name on every slide, and put the follow-up link at both
ends so that participants can find the material afterward.

---

## 3 · IRTF/NMRG: DSL-to-configuration workflow

<div class="thesis">In the NMRG chat I proposed that an LLM generate a constrained DSL and that a deterministic compiler generate device configuration.</div>

<div class="flow">
  <div class="flow-step"><strong>Human intent</strong></div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><strong>LLM</strong></div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><strong>Narrow DSL</strong><br><span class="small">reviewable policy</span></div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><strong>Compiler</strong><br><span class="small">deterministic</span></div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><strong>Candidate config</strong></div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><strong>Validate + apply</strong></div>
</div>

- IRTF Research Groups work on longer-term research; NMRG covers network management.
- The IRTF stream publishes Informational or Experimental RFCs, not Internet Standards.
- Laurent Ciavaglia suggested that I document the issues, challenges, and viewpoints in a draft.

<div class="debate"><strong>Discussion I had:</strong> Pedro Martinez-Julia and I discussed whether an organization-specific DSL improves safety and reviewability at the cost of generalization and interoperability.</div>

<div class="sources">
<a href="https://www.irtf.org/">IRTF overview</a> ·
<a href="https://www.rfc-editor.org/rfc/rfc5743.html">IRTF RFC stream</a> ·
<a href="https://datatracker.ietf.org/meeting/127/session/nmrg/">NMRG session</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/chatlog-127-nmrg-202611171100-00">archived chat</a><br>
Slides: <a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-nmrg-sessb-5-an-agentic-ai-framework-for-hallucination-mitigation-in-network-intent-translation-00">intent translation</a> ·
Drafts: <a href="https://datatracker.ietf.org/doc/html/draft-gu-nmrg-intent-translator-05">translator -05</a> ·
<a href="https://datatracker.ietf.org/doc/html/draft-pedro-ite-02">translation engine -02</a>
</div>

???
The IRTF is the IETF's research sibling. The IETF focuses on shorter-term
engineering and standards; the IRTF organizes longer-horizon work in Research
Groups. NMRG—the Network Management Research Group—is one of those groups.

The distinction matters because the RFC series has multiple streams. An IRTF
draft can ultimately become an Informational or Experimental RFC after
Research Group review, IRSG approval, an IESG conflict check, and RFC Editor
processing. It does not become an Internet Standard. So Laurent's invitation
was to write an Internet-Draft for research-group discussion, not a promise
that the idea was adopted or would become an RFC.

The invitation is preserved in the archived Tuesday chat. I wrote that, as
someone who uses LLMs to write code every day, I would be more comfortable
using them to design DSLs, write compilers, and translate intent into a DSL
than letting them directly generate policy or live device changes. The last
step should come from a deterministic compiler.

Pedro Martinez-Julia replied that most proposals already represent policy in
a DSL and pointed to draft-pedro-ite-02. I then sharpened the tradeoff: DSL
generality may be inversely related to safety. A deliberately narrow top-level
language could be unique to an organization's infrastructure, with more
general intermediate languages lower in the stack. Pedro agreed with using
DSLs but noted that a language per organization prevents generalization.

Laurent Ciavaglia called the observation useful, remembered earlier NMRG work
on LLM-generated network configuration, and suggested that I write the issues,
challenges, and viewpoints in a draft. I recorded that as a possible NMRG
Internet-Draft topic.

The session's intent-translator presentation is adjacent, not identical, to
this proposal. It uses a grammar compiler and constrained decoder to generate
a structured policy, then schema and semantic checks before acceptance. Its
own slides say accuracy and latency still need evaluation. My proposed
boundary is farther downstream: even a validated policy should reach device
configuration through deterministic, inspectable compilation.

The debate therefore has two layers. First, where must nondeterministic model
output stop? Second, how much generality should a policy language sacrifice
for local safety and reviewability? Those are research questions worth
measuring before declaring a universal interface.

---

## 4 · AI use in IETF documents and review

<div class="thesis">In GENAREA I heard discussion of draft volume, AI-generated list mail, disclosure, automatic minutes, and limits on volunteer review capacity.</div>

- The submission study reported 2,678 new individual drafts versus 1,127 in its comparison period; working-group adoption stayed nearly flat.
- A detector classified 26.6% of scored August list mail as AI-generated and 5.7% as Mixed; the result depends on the detector.
- The draft-volume study did not attribute the increase to AI, so the two measurements do not establish causation.

<div class="debate"><strong>Discussion I heard:</strong> Participants disagreed about disclosure, author or draft limits, intake gates, and whether AI-assisted review can reduce rather than increase verification work.</div>

<div class="sources">
Slides:
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-genarea-internet-draft-submissions-2016-2026-00">Internet-Draft submissions, 2016–2026</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-genarea-ai-generated-text-on-ietf-mailing-lists-00">AI-generated text on IETF lists</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-genarea-auto-minutes-00">Automatic meeting minutes</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-genarea-disclosure-or-an-ai-did-my-homework-00">disclosure</a> ·
<a href="https://datatracker.ietf.org/doc/agenda-127-genarea/01/">guiding questions</a>
</div>

???
The General Area session put several measurements next to each other. New
individual Internet-Drafts in the measured period were about 2.4 times the
earlier baseline: 2,678 versus 1,127. All posted submissions were about 1.6
times higher. Yet adopted working-group version-zero drafts were essentially
flat: 232 versus 231. The new drafts were also much longer on average.

A separate presentation estimated that in August 2026, 26.6 percent of scored
IETF mailing-list messages were AI-generated and another 5.7 percent mixed.
That estimate depends on a detector and deserves the usual caution. More
importantly, the draft-volume analysis did not detect AI use at all. These are
two concurrent observations, not proof that one caused the other.

The measurement deck stated that AI generated almost all of the presentation.
The agenda also included automatic-minutes tooling. Participants therefore
discussed AI while also using it to produce slides, minutes, email, drafts, and
reviews.

I focused on review capacity. Tool-assisted authors can produce text faster
than volunteer reviewers can validate its technical claims. Disclosure rules
do not by themselves increase that capacity.

That produced real disagreement. Some argued for disclosure, draft or author
limits, stronger intake stages, or norms against machine-generated engagement.
Others argued that the accountable human remains responsible regardless of
tools, that detection is fallible, and that generated summaries and first-pass
reviews can help with the very volume AI creates. The GENAREA agenda explicitly
raised conduct, accountability, workload, consensus, and the meaning of
independent running code. It was a forum to expose ideas, not a consensus call,
so those policy choices remain unsettled.

In my Friday note I considered how people use LLMs to draft, summarize, query,
and navigate long specifications. I want tools that trace every generated
claim to an exact section, identify contradictions, and help reviewers inspect
the authoritative text rather than replace it. A specification must support
human consensus and reliable machine-assisted inspection.

---

## 5 · Workload identity and authorization for AI agents

<div class="thesis">In WIMSE I heard proposals to apply workload identity, OAuth, and runtime-held credentials to short-lived agent processes.</div>

- AIMS composes workload identity, OAuth, and runtime credential mechanisms.
- WAG binds authorization to an attested workload instance.
- The runtime keeps short-lived credentials outside the model context.

<div class="debate"><strong>Discussion I heard:</strong> Participants disagreed about composing deployed standards versus deriving a design from agent requirements; they also questioned AIMS's scope, name, and missing-gap analysis.</div>

<div class="sources">
Slides:
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-wimse-aims-02">AIMS</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-wimse-workload-authorization-grant-wag-01">Workload Authorization Grant</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-wimse-sessa-cross-organizational-delegation-for-ai-agents-00">Cross-organizational delegation</a><br>
Drafts:
<a href="https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/">AIMS</a> ·
<a href="https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/">WAG</a> ·
<a href="https://datatracker.ietf.org/doc/minutes-127-wimse-202611182200/">session debate</a>
</div>

???
The line from my WIMSE notes is, "the agent is a workload." Existing systems
already know how to give a running workload a verifiable
identity, obtain short-lived credentials, and authorize calls without putting
a static API key in a configuration file.

AIMS—the AI agent identity model—composes existing pieces such as WIMSE,
SPIFFE, and OAuth rather than proposing a new universal agent protocol. The
runtime, not the language model, handles credentials. The model can decide
that it wants to invoke a tool, but the credential should never enter the
prompt or reasoning context.

The Workload Authorization Grant addresses the scaling problem behind this.
Registering every ephemeral workload as a durable OAuth client is awkward and
often produces long-lived secrets. WAG instead lets an authorization server
accept an attested workload identity and issue a constrained token. One chat
participant proposed replacing service accounts with WAG.

Cross-organizational delegation is where Community Systems questions appear.
"This is Alice's agent" is not enough. A relying service needs to know which
organization authenticated the workload, which user or principal delegated
to it, which scope survived each hop, and which concrete action is being
attempted now.

Participants did not treat that composition as complete. One participant
asked whether starting from requirements rather than today's standards would
produce a different design; the presenter answered that almost nobody gets a
greenfield. Others said the document's bigger picture was unclear, requested a
section on gaps, and noted that making the framework merely advisory could
leave concrete action verification and accountability unresolved. Even the
name drew criticism. The disagreement concerned whether to compose deployed
mechanisms first or derive the design from a complete requirements analysis.

I would separate model output from the runtime that identifies, authorizes,
and records actions. That boundary lets an implementation change models
without changing its authority model.

---

## 6 · Delegated agent authority and provenance

<div class="thesis">I compared signed delegation-chain proposals with OpenA2A's request for standards work on runtime behavior checks.</div>

- The A2A proposal carries a signed chain from the principal through each spawned agent.
- Each delegation hop attenuates scope; a child cannot recover its parent's full authority.
- Authentication does not establish that runtime behavior complies with delegated intent.

<div class="debate"><strong>Discussion I heard:</strong> Participants had no agreed standard or IETF venue for checking runtime behavior after authentication and authorization.</div>

<div class="sources">
Slides:
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-hotrfc-sessa-02-agent-to-agent-trust-identity-and-verifiable-provenance-00">Agent-to-Agent Trust, Identity, and Verifiable Provenance</a><br>
Drafts:
<a href="https://datatracker.ietf.org/doc/draft-tonyai-a2a-trust/">A2A trust</a> ·
<a href="https://datatracker.ietf.org/doc/draft-fane-opena2a-aap/">OpenA2A Agent Authentication Protocol</a> ·
<a href="https://mailarchive.ietf.org/arch/msg/hotrfc/X7p0SKl22oqmkbvUhMKe-R31lk4/">runtime-check debate</a>
</div>

???
The HotRFC agent-to-agent talk described a delegation chain in which one agent
spawns or calls another agent, which may call another. The receiver should be able to
verify a signed chain: the originating principal, each delegating agent, and
the scope that remains. The proposal builds on existing X.509 and OAuth
mechanisms and binds a presented token to the current key, rather than treating
it as a free-floating bearer secret. The presenter reported three running
implementations.

Attenuation is the central property. If the parent can read and write ten
resources, a child created for one report should receive only the subset it
needs. Each hop can narrow authority; no hop should silently widen it. That is
the same shape as capability discipline and Promise Theory's emphasis on what
each participant can actually promise.

The OpenA2A presentation addressed behavior after authentication. An agent can
self-assert an identity while acting differently from its stated purpose. Short-lived tokens,
local verification, and confinement limit damage, but runtime intent still
has to be compared with runtime behavior. OpenA2A aims to keep secrets outside
the agent's reasoning context, much like the AIMS runtime boundary.

The presenter explicitly asked which venue should handle runtime-misbehavior
work because no standard yet covers it. Existing venue boundaries complicate
that choice:
identity groups can define claims and token binding, authorization groups can
define permitted actions, and audit work can record outcomes, but none alone
proves that an agent stayed faithful to intent during execution. More runtime
checking can also become surveillance or an interoperability burden. The chain
is useful, but the community has not agreed which behavior evidence belongs in
an Internet protocol.

For us, provenance should therefore record both social and technical facts:
who delegated, what was delegated, which code or workload acted, and what it
actually did. Authentication alone answers only the first part of that chain.

---

## 7 · HTTP crawler control: AIPREF, WebBotAuth, and MOLE

<div class="thesis">I compared three proposals that address use preferences, bot authentication, and privacy-preserving rate limits; none controls crawler behavior by itself.</div>

- **AIPREF** expresses use preferences but does not enforce them.
- **WebBotAuth** authenticates automated requests but does not decide whether to accept them.
- **MOLE** uses endorsements and private value credentials to allocate rate-limit capacity.

<div class="debate"><strong>Discussion I heard:</strong> Participants disagreed about endorsement authorities, gatekeeping, anti-abuse guidance, user privacy, operator cost, and centralization risk.</div>

<div class="sources">
Slides: <a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-mole-mole-architecture-02">MOLE Architecture</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-aipref-sessa-attaching-preferences-with-cross-vendor-policy-tokens-00">AIPREF policy tokens</a><br>
Debate: <a href="https://datatracker.ietf.org/doc/minutes-127-aipref/">AIPREF minutes</a> ·
<a href="https://datatracker.ietf.org/doc/minutes-127-webbotauth/">WebBotAuth minutes</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/minutes-127-mole-00">MOLE minutes</a> ·
<a href="https://datatracker.ietf.org/doc/draft-jms-mole-architecture/">MOLE draft</a>
</div>

???
The proliferation of HTTP crawlers and bots was one of the week's recurring
problems, and nobody presented a complete control. Sites pay the bandwidth and
operational cost; useful search, archiving, accessibility, and personal agents
look similar on the wire to extraction and abuse; sophisticated bots can ignore
polite signals; and aggressive controls push the web toward CAPTCHAs, invasive
fingerprinting, accounts, paywalls, or content disappearing from public view.

IETF 127 exposed three distinct layers. AIPREF lets a publisher express how
content may be used, including AI training. Its work explicitly separates use
preferences from crawler access, and preferences have no built-in enforcement
or audit. The group also debated robots.txt parser incompatibilities: one
apparently simple attachment could accidentally allow fetching content that
was previously disallowed.

WebBotAuth uses HTTP message signatures so a site can authenticate automated
traffic. That can support accountability and policy, but authentication does
not say whether a request is desirable. Its minutes record concern about
centralization and gatekeeping for independent crawlers, and keep user-level
tracking and reputation out of scope.

MOLE asks how a site can distinguish a useful automated client from abusive
traffic without demanding a universal identity or tracking users across the
web.

The architecture has anchors, moderators, clients, and sites. A client earns
an endorsement from an anchor. A site decides which moderators and trust
relationships it accepts. The client can redeem the endorsement privately,
without revealing which one of the site's accepted anchors it selected. The
site then issues a separate, stateful value credential. That value can be
incremented for good participation or decremented as requests consume scarce
resources. Presentations remain unlinkable where the protocol promises them to
be.

I noted that MOLE does not require a client to prove that a human operates it.
It can support browsers, scripts, and agents, and it separates reputation
bootstrapping from local resource policy.

MOLE's BoF strongly supported doing the work, but governance was disputed.
Participants pushed to put deployment guidance, anti-abuse safeguards, and
policy effects into the charter rather than defer them all to other bodies.
The charter also has to resist centralization while allowing sites to decide
which endorsements and capacities they trust. The protocol leaves those
governance choices to deployments.

My notes compare the trust path with PromiseGrid's transitive trust and
exchange-rate ideas. That comparison is mine, not a claim made by the MOLE
draft. MOLE carries a site-local notion of spendable value, but it does not
define quantitative conversion between independently issued bearer tokens.

I recorded a related research question: can independently governed communities
exchange constrained, convertible bearer value without producing a global
identity or a speculative currency? MOLE provides privacy and redemption
mechanisms that could support an experiment.

---

## 8 · vCon references to external order records

<div class="thesis">In the vCon session I followed the question of how a conversation container should reference an order that another system owns.</div>

- vCon packages participants, dialog, attachments, and analysis in a standard JSON container.
- An agent's tool result can carry an order identifier and the reasoning trail around it.
- An external order reference needs defined resolution, integrity, and version semantics.

<div class="debate"><strong>Discussion I heard:</strong> The group discussed using an attachment now versus defining a general decision-and-commitment abstraction first; a participant also objected to removing privacy from the charter.</div>

<div class="sources">
Slides: <a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-vcon-how-does-a-vcon-point-to-an-order-ai-agent-purchases-and-order-records-00">How does a vCon point to an order?</a> ·
<a href="https://datatracker.ietf.org/meeting/127/session/vcon/">vCon session</a><br>
Drafts: <a href="https://datatracker.ietf.org/doc/draft-ietf-vcon-vcon-core/">vCon core</a> ·
<a href="https://datatracker.ietf.org/doc/draft-birkholz-vcon-ai-agent-extension/">AI-agent extension</a> ·
<a href="https://datatracker.ietf.org/doc/minutes-127-vcon/">minutes</a>
</div>

???
vCon is a standard container for conversation data: who participated, the
dialog itself, attachments, and derived analysis. The working group is making
the JSON structure interoperable across systems that otherwise preserve calls,
messages, transcripts, and bot interactions differently.

The IETF 127 presentation asked how a vCon should point to an order when an AI
agent makes a purchase.

The agent extension can record tool calls and tool results. A result may
contain an order identifier. But an identifier is not automatically a durable
reference. Is it globally meaningful? Which system resolves it? Can the order
be amended? How does a later reviewer prove that the referenced record is the
same one the conversation meant?

Participants distinguished a reference from a copy: the vCon points to the
order but does not contain the authoritative order. The conversation records intent,
authorization, and sequence. The commerce system remains authoritative for
price, fulfillment, refunds, and current state. Copying the order into the
conversation would create two records that can diverge.

The room did not settle the representation. One view favored an attachment as
the current mechanism for referencing an external business event. Another
wanted a more general abstraction for decisions, commitments, and applied
policy before specializing transaction types. The group had not decided
whether to specify the motivating case first or wait for a general model.

Privacy was also an explicit charter dispute. A revised charter had dropped
its privacy section; a participant objected that redaction, lifecycle, and
consent work are driven by the sensitivity of the contained data. The chairs
agreed to restore it. The container's evidentiary value and its privacy risk
grow together.

I would apply the same boundary in Community Systems. A narrative or event log
can preserve why something happened without becoming the current state of
every object it mentions. I would require explicit reference semantics—identifier,
resolver, integrity proof, and version—not one giant record that absorbs all
domains.

---

## 9 · Self-Addressing Identifiers in SATP

<div class="thesis">I followed a proposal to use content-derived identifiers for SATP originator and beneficiary context.</div>

- A Self-Addressing Identifier is derived from, and embedded in, the content it names.
- The reference survives a change of server while detecting a change of bytes.
- SATP can link an asset transfer to originator and beneficiary context without copying that context into every message.

<div class="debate"><strong>Discussion I heard:</strong> The presenter asked whether SATP should adopt SAIDs, add COSE and JOSE forms, and use them in Stage 0 while the core protocol was still changing.</div>

<div class="sources">
Slides: <a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-satp-self-addressing-identifiers-said-for-secure-asset-transfer-context-00">SAIDs for secure asset-transfer context</a> ·
<a href="https://datatracker.ietf.org/meeting/127/session/satp/">SATP session</a><br>
Draft: <a href="https://datatracker.ietf.org/doc/draft-ssmith-said/">Self-Addressing Identifier</a> ·
<a href="https://datatracker.ietf.org/doc/minutes-127-satp/">minutes</a>
</div>

???
SATP is the Secure Asset Transfer Protocol. One presentation explored how a
transfer can carry references to originator and beneficiary legal context in a
way that remains cryptographically bound to the intended material.

A normal URL primarily tells us where to fetch something. If the content moves,
the link may break; if content at that location changes, the same URL may now
mean different bytes. A Self-Addressing Identifier derives its identifier from
the content and embeds that identifier into the content's own representation.
The construction lets a verifier detect substitution while allowing the
object to be obtained from different hosts.

The proposal applies the same semantic idea across CESR, COSE, and JOSE
representations. In SATP, a transfer can refer to the legal or policy context
held by each side rather than stuffing those documents into every protocol
message. My notes flagged a discussion of protocol messages that may be
legally binding. That makes reference integrity more than an optimization: a
later dispute needs to recover exactly which context the parties referenced.

The presentation ended with three questions rather than a settled direction:
should SATP adopt the individual SAID draft, should the draft add COSE/CBOR and
JOSE/JSON forms, and should Stage 0 use SAIDs for these artifacts? Meanwhile,
the working group was still resolving core review issues. It separately voted
against a major refactor that would have abstracted transport and reset the
document's path. The controversy is partly technical and partly sequencing:
how much new identifier machinery should enter while the transfer core itself
is still converging?

This connects directly to the vCon question. In both cases, one record points
to an authoritative object owned elsewhere. SAIDs add a content-addressed
integrity mechanism. They do not by themselves establish that the content is
true, lawful, current, or authorized; they establish which content was named.

I would keep content identity and evidentiary validity as separate properties
in a provenance design.

---

## 10 · KV-cache placement and network architecture

<div class="thesis">I compared a network-aware KV-cache control plane with Northstar's endpoint-controlled design for AI training traffic.</div>

- KV-cache work treats reusable inference state as a movable resource with location and network cost.
- Northstar uses sender-controlled source routing over a static fabric and optimizes tail completion time.
- Local LLM discovery uses DNS-SD for endpoint configuration but leaves authentication and authorization to other mechanisms.

<div class="debate"><strong>Discussion I heard:</strong> The designs place traffic and state information in different locations: a cache directory and control plane, or adaptive senders over a static fabric.</div>

<div class="sources">
Slides: <a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-net4ai-an-internet-for-the-kv-cache-siddhant-ray-00">An Internet for the KV cache</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-irtfopen-mark-handley-big-dumb-networks-00">Big Dumb Networks</a><br>
Draft: <a href="https://datatracker.ietf.org/doc/draft-cui-dawn-local-llm-api-discovery/">Local LLM API discovery</a>
</div>

???
Large-model inference creates a valuable intermediate object: the key-value
cache built while processing a prompt. Reusing that cache can avoid repeated
computation, but only if the system knows where the cache lives, whether it is
compatible, and whether moving it costs less than recomputing it. The Net4AI
talk therefore proposed a directory and control plane that makes network
conditions part of cache placement.

Mark Handley's Northstar talk described a different design for large-scale AI
training. The design keeps the fabric simple and
static. Let senders spray traffic across available paths, use source routing,
and adapt at the edge. Average flow performance is less important than the
tail: a distributed training step waits for the last required transfer. The
slides describe the design at the scale of 131,072 GPUs.

These are not necessarily contradictory systems. Inference cache placement
has to decide where state should exist over longer intervals. A training
fabric has to deliver synchronized bursts predictably at enormous scale. The
common point is that application semantics—reusable state in one case, barrier
completion in the other—determine which network measurement matters.

They place control information in different components. A global cache
directory can optimize placement with a broad view,
but adds coordination, freshness, privacy, and failure questions. A simple
fabric with adaptive senders avoids that network control plane, but pushes
complexity and sufficient feedback to every endpoint. IETF and IRTF audiences
were seeing different workloads and timescales, so the contrast is a design
debate rather than a single winner.

A HotRFC draft brought the same principle down to one local link. DNS-SD can
advertise a local LLM API profile and base URL. But a discovered record is
untrusted. Discovery hands a candidate endpoint to configuration; it does not
authenticate the service or authorize sending sensitive prompts.

I would treat discovered endpoint and route information as untrusted input
until separate authentication and authorization mechanisms validate its use.

---

## 11 · Audit-report discovery and agent traceability

<div class="thesis">I compared two narrow discovery proposals with the broader AUDIT BoF proposal for cross-domain agent traces.</div>

- Rules as Code has evaluators; unresolved work includes rule publication, versioning, signatures, and applicability.
- `/.well-known/reports.json` makes compliance reports discoverable by machines.
- Report discovery does not establish applicability, authenticity, enforcement, or evidentiary validity.

<div class="debate"><strong>Discussion I heard:</strong> The AUDIT BoF voted 60 yes and 85 no on forming a working group under the proposed charter; objections covered privacy, incentives, threat models, and use cases.</div>

<div class="sources">
Slides: <a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-hotrfc-sessa-rules-as-code-for-ai-agents-00">Rules as Code for AI Agents</a> ·
<a href="https://datatracker.ietf.org/meeting/127/materials/slides-127-hotrfc-sessa-auditsjson-automated-discovery-of-audit-reports-00">audits.json / automated report discovery</a><br>
Draft: <a href="https://datatracker.ietf.org/doc/draft-dkg-reports-json/">reports.json</a> ·
Debate: <a href="https://datatracker.ietf.org/doc/minutes-127-audit/">AUDIT BoF minutes</a>
</div>

???
Two HotRFC presentations addressed machine-readable policy and report discovery.

Rules as Code is not mainly blocked on policy engines. Systems such as OPA and
Cedar already evaluate structured policy. The harder supply-chain questions
are: Where was the applicable rule published? Which version applied at the
time of an action? Who signed it? How does an agent discover that the rule
governs this resource? What evidence shows which inputs and rule version
produced a decision?

The audits.json proposal, since renamed reports.json in the current draft,
takes one small and deployable slice of that problem. An organization can
publish a `/.well-known/reports.json` resource that points to regulatory and
compliance reports in a consistent schema. A person, regulator, or automated
tool no longer has to hunt through a web site and guess which PDF is the
current report.

That mechanism deliberately does not prove that a report is honest, that it
satisfies a regulation, or that a service behaved as claimed. It solves
discovery. Other layers still need publisher authentication, content
integrity, jurisdiction and applicability rules, and evidence that links a
particular action to the governing policy.

For Community Systems, I would test a composition of discoverable rules,
content-bound identifiers, attenuated authority, and append-only decision
evidence. Each component should remain independently verifiable.

The AUDIT working-group-forming BoF showed why the larger stack is
controversial. Proponents argued that no single operator sees a multi-domain
agent chain and that ordinary logs cannot give an untrusted auditor verifiable
correlation. Critics said the charter started with elaborate audit machinery
before proving the problem, did not model the political economy of audit
providers, could privilege operators over users, and underspecified privacy,
threats, and trust domains. Some argued existing recordings or OpenTelemetry
could supply much of the value.

The formation poll was 60 yes and 85 no, with 11 expressing no opinion. The
Area Director declined to charter the group in that form and sent it back for
scope refinement and a possible second BoF. That does not reject traceability;
it says that making records discoverable is much easier than agreeing who may
collect them, who they protect, and what they prove.

---

class: center, middle

# Technical conclusions

<div class="takeaways">
<strong>Authority:</strong> I would require delegation to attenuate and retain its provenance.<br><br>
<strong>Evidence:</strong> I would use stable references with explicit resolution and integrity semantics.<br><br>
<strong>Documents:</strong> I expect specifications to support human review and source-linked model assistance.
</div>

<div class="debate"><strong>Unresolved across sessions:</strong> AI-assisted production can exceed review capacity; no single crawler proposal combines use preferences, request authentication, and resource allocation.</div>

## Experiments I would propose to CSWG

Constrained DSL compilation · policy/evidence/provenance composition · source-linked specification review

<div class="sources">
Reference: <a href="https://datatracker.ietf.org/meeting/127/agenda/">IETF 127 agenda and materials</a>
</div>

???
I grouped my conclusions by authority, evidence, and document tooling.

Across those areas, AI-assisted production is increasing the volume of drafts,
mail, slides, minutes, and code without increasing trusted human review at the
same rate. Automated HTTP clients are also increasing demand on open services,
while use preferences, bot identity, and privacy-preserving rate limits address
different parts of crawler control. Both discussions include cost allocation,
gatekeeping, and open participation.

First, authority should get narrower as it crosses boundaries, while retaining
enough provenance to say who delegated what. That connects WIMSE, A2A, and the
runtime separation between an agent's reasoning and its credentials.

Second, evidence needs references that machines can discover and verify
without collapsing every domain into one database. That connects vCon order
references, SAIDs, reports.json, and Rules as Code.

Third, standards documents now serve two audiences at once. Human rough
consensus remains the source of legitimacy, but models increasingly mediate
how people write, navigate, review, and implement the text. Tooling has to
increase review leverage without hiding the authoritative source.

I would propose three CSWG experiments: constrained DSL-to-configuration
compilation; composition of policy, evidence, and provenance mechanisms; and
model-assisted specification review that cites exact source text. Each
experiment should state a specific interoperability question and collect
implementation results before proposing standards work.
