# **Mitsurugi Combos**

Visual flowcharts link the key cards to the play pattern for each combo line. Use the preview in VS Code to render the diagrams and images.

---

## 1. Habakiri / Pre-Preparation of Rites

```mermaid
%%{init: {"securityLevel": "loose", "flowchart": {"htmlLabels": true}}}%%
flowchart TB
	start(["<img src='./AmenoHabakirinoMitsurugi-ALIN-EN-SR-1E.png' width='120'/><br/>Activate Habakiri from hand"])
	start --> prayers(["<img src='./MitsurugiPrayers-SUDA-EN-C-1E.png' width='120'/><br/>Use Prayers → tribute Habakiri → add Aramasa & revive Saji"])
	prayers --> aramasa(["<img src='./MitsuruginoMikotoAramasa-ALIN-EN-SR-1E.png' width='120'/><br/>Normal Aramasa → search Kusanagi"])
	aramasa --> granite["Gallant Granite<br/>Xyz w/ Saji → detach Aramasa → add Nibiru"]
	granite --> ritual(["<img src='./MitsurugiRitual-SUDA-EN-UR-1E.png' width='120'/><br/>Mitsurugi Ritual → Murakumo (use NSS + Kusanagi)"])
	ritual --> murakumo(["<img src='./AmenoMurakumonoMitsurugi-SUDA-EN-UR-1E.png' width='120'/><br/>Murakumo → add Mirror → self-revive"])
	murakumo --> futsu(["<img src='./FutsunoMitamanoMitsurugi-SUDA-EN-SR-1E.png' width='120'/><br/>Ritual again → summon Futsu using Murakumo"])
	futsu --> mirror(["<img src='./MitsurugiMirror-ALIN-EN-C-1E.png' width='120'/><br/>Mirror → tribute Futsu → resummon Habakiri"])
	mirror --> board["End-board<br/>Photon Lord + I:P Masquerena + set Great Purification"]

	classDef board fill:#222,color:#fff,stroke:#666,stroke-width:2;
	class board board;
```

- **Remember:** Night Sword Serpent revives after the first ritual and links with Gallant Granite for `I:P Masquerena`, while Kusanagi recycles `Mitsurugi Ritual` to enable the second summon chain.

---

## 2. Aramasa Starter

```mermaid
%%{init: {"securityLevel": "loose", "flowchart": {"htmlLabels": true}}}%%
flowchart TB
	aramasaStart(["<img src='./MitsuruginoMikotoAramasa-ALIN-EN-SR-1E.png' width='120'/><br/>Normal Aramasa → search Habakiri"])
	aramasaStart --> habakiriChain(["<img src='./AmenoHabakirinoMitsurugi-ALIN-EN-SR-1E.png' width='120'/><br/>Habakiri chain → summon Saji → add Ritual"])
	habakiriChain --> ritualSummon(["<img src='./MitsurugiRitual-SUDA-EN-UR-1E.png' width='120'/><br/>Ritual → Habakiri (tribute NSS + Kusanagi)"])
	ritualSummon --> graniteLine["Gallant Granite<br/>Xyz Aramasa + NSS → search Nibiru"]
	graniteLine --> murakumoLine(["<img src='./AmenoMurakumonoMitsurugi-SUDA-EN-UR-1E.png' width='120'/><br/>Second Ritual → summon Murakumo using Habakiri"])
	murakumoLine --> prayersStep(["<img src='./MitsurugiPrayers-SUDA-EN-C-1E.png' width='120'/><br/>Habakiri adds Prayers → tribute Murakumo → add Futsu & summon Saji"])
	prayersStep --> mirrorFinish(["<img src='./MitsurugiMirror-ALIN-EN-C-1E.png' width='120'/><br/>Mirror → tribute Habakiri → summon Futsu"])
	mirrorFinish --> payoff["Board Setup<br/>I:P Masquerena + Murakumo + Futsu follow-up"]

	classDef payoff fill:#222,color:#fff,stroke:#666,stroke-width:2;
	class payoff payoff;
```

- **Trigger notes:** Murakumo recovers `Mitsurugi Mirror`, Futsu tutors `Great Purification`, and the revived Habakiri keeps ritual materials flowing.

---

## 3. Prayers-Only Line

```mermaid
%%{init: {"securityLevel": "loose", "flowchart": {"htmlLabels": true}}}%%
flowchart TB
	prayersStart(["<img src='./MitsurugiPrayers-SUDA-EN-C-1E.png' width='120'/><br/>Prayers → add Habakiri"])
	prayersStart --> habakiriSet(["<img src='./AmenoHabakirinoMitsurugi-ALIN-EN-SR-1E.png' width='120'/><br/>Habakiri → summon/tribute Saji → add Ritual"])
	habakiriSet --> ritualHabakiri(["<img src='./MitsurugiRitual-SUDA-EN-UR-1E.png' width='120'/><br/>Ritual → resummon Habakiri (send NSS + Aramasa)"])
	ritualHabakiri --> graniteStep["Gallant Granite<br/>NSS + Kusanagi → Xyz → search Nibiru"]
	graniteStep --> murakumoFollow(["<img src='./AmenoMurakumonoMitsurugi-SUDA-EN-UR-1E.png' width='120'/><br/>Ritual → Murakumo"])
	murakumoFollow --> finisher(["<img src='./MitsurugiGreatPurification-SUDA-EN-C-1E.png' width='120'/><br/>Habakiri GY → add Great Purification → link climb into I:P"])

	classDef finisher fill:#222,color:#fff,stroke:#666,stroke-width:2;
	class finisher finisher;
```

- **Key follow-up:** Hold `Great Purification` as interruption while `I:P Masquerena` converts into `Knightmare Unicorn` or `S:P Little Knight` on the opponent's turn.
