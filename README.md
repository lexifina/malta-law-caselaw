# Malta law: court judgments

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Malta's case law, which global-law reads at `malta/national/caselaw/`.

Judgments of the Courts of Malta (Qorti Kostituzzjonali, Qorti tal-Appell, Qorti tal-Appell Kriminali, Qorti Civili, Qorti Kriminali, Qorti tal-Magistrati and the tribunals and boards whose decisions the Courts publish), from the Courts' online judgments service (ecourts.gov.mt/onlineservices/Judgements). The portal answers automated clients with a Cloudflare challenge, so each text comes from the Internet Archive's copy of the portal's own PDF export of that judgment; only the PDF's text layer is kept, in the language the court wrote it (mostly Maltese, some English). One file per judgment and one commit per judgment, dated the decision day. Protected cases (minors, family, sexual and domestic-violence offences, mental health, asylum and immigration) are left out, as are scanned judgments with no text layer (for now).

Layout: `<court>/<year>/<case-number>-<portal-id>.md`, each with YAML front matter (court, date, number, url, source).

Currently: 878 judgments from 1987-01-20 to 2001-11-26 (0.5% of the 171,308 document ids the portal has given out); 102 held back as protected or undated, 20 scanned without a text layer.
