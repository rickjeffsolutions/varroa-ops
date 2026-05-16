# VarroaOps Inspector Guide
## Compliance Report Verification — Apiary Audit Protocol v2.3

> **NOTE TO SELF**: Marek still hasn't confirmed if the EU regs changed the threshold tables again. Using 2024-Q2 values for now. If an inspector pushes back, stall and call me. — T.

---

### Overview

VarroaOps generates compliance reports for registered apiaries at configurable intervals (default: 72h). This guide is intended for **certified apiary inspectors** conducting official audits under national or EU regulatory frameworks. If you received this document from a beekeeper and not from us directly, please check the report signature hash (Section 4) before proceeding.

The system tracks:
- Varroa mite infestation index (VMI) per hive
- Treatment event logs (oxalic acid, Apivar, Apiguard, etc.)
- Queen status transitions
- Colony weight anomalies
- Winter loss probability estimates (don't trust these too much — model is still garbage, JIRA-8827)

---

### Section 1: Reading the Report Header

Every generated PDF or JSON export starts with a header block. Example:

```
Report ID   : VOP-2024-0093
Apiary UID  : APR-NL-44291
Generated   : 2024-11-07T02:14:31Z
Firmware    : sensor-node v1.8.2
Schema      : compliance/eu-bee-health/2024-Q2
Signature   : a3f8e1...c029b
```

**Report ID**: Sequential per apiary, NOT globally unique across the platform. Two different apiaries can both have report `VOP-2024-0001`. Yeah I know. TODO: fix this before we go to Germany (#441).

**Apiary UID**: Cross-reference with the national registry. Format is `APR-{ISO country}-{registry number}`. If the country code is missing, the apiary was registered during the beta and the owner needs to re-register. You can still validate the data but note it in your findings.

**Schema**: This tells you which regulatory thresholds were applied. If you're auditing under a different framework than what's listed here, the thresholds *will not match* and you should request a re-export. Call support, don't just guess.

---

### Section 2: VMI Thresholds and Alert Levels

<!-- TODO: ask Fatima to double-check the Dutch thresholds, I got these from a 2019 RIVM PDF and I'm not 100% -->

| Alert Level | VMI Range | Action Required |
|-------------|-----------|-----------------|
| GREEN       | 0 – 2.0%  | None            |
| YELLOW      | 2.1 – 5.0%| Monitor closely |
| ORANGE      | 5.1 – 8.0%| Treatment recommended |
| RED         | > 8.0%    | Mandatory treatment, report to authority |

VMI is calculated as: `(mites counted) / (bees counted) * 100`

The sensor wash method gives ±0.4% error margin. The sticky board method (some older nodes still use this) gives ±1.2%. The report will specify which method was used in the `measurement_method` field. **If this field is blank, the reading is from manual entry and should be treated as unverified.**

---

### Section 3: Treatment Log Verification

Each treatment event looks like this in the JSON export:

```json
{
  "event_id": "TRT-8823",
  "hive_id": "H-04",
  "substance": "oxalic_acid_drip",
  "dose_ml": 5.0,
  "operator_id": "USR-2291",
  "timestamp": "2024-09-14T08:30:00Z",
  "temp_celsius": 8.2,
  "witnessed": false
}
```

`witnessed: false` means no secondary confirmation was logged. This is not automatically a violation but you should flag it if oxalic acid was applied and temperature was below 6°C — the efficacy drops and the beekeeper should have noted it. We log ambient temp from the hive sensor, not from a weather station, so there can be a 1-2° discrepancy. Pas de panique.

**Gaps in the treatment log**: If there's a period longer than 30 days with a RED VMI and no treatment event, VarroaOps will flag this automatically as `COMPLIANCE_GAP`. You should see it highlighted in the PDF summary. If it's not highlighted and you found a gap manually — that's a bug, please email bugs@varroa-ops.io with the Report ID. We have a bounty. Not a big one. But still.

---

### Section 4: Verifying Report Signatures

<!-- this section is honestly a mess because we changed the signing keys in March and Dmitri never finished the migration docs -->

Reports signed after 2024-03-01 use Ed25519. Before that date, HMAC-SHA256. The verification tool is available at:

```
https://verify.varroa-ops.io/check
```

Or via CLI:

```bash
vop-cli verify --report VOP-2024-0093.json --pubkey inspector_pubkey.pem
```

If you get `SIGNATURE_MISMATCH`, the report has been modified after generation. Do not accept it. If you get `KEY_UNKNOWN`, the signing key isn't in the inspector trust store — this can happen with reports from the beta period (before 2023-06-01). Contact us.

If the beekeeper claims the CLI is wrong: it isn't. Het spijt me.

---

### Section 5: Challenging a Report

You are absolutely allowed to challenge a VarroaOps report. The system is not infallible. Sensor calibration drifts. Owners can (and do) manually override readings. If something looks wrong:

1. Request the raw sensor CSV export (the beekeeper can download this from their dashboard — `Settings > Data Export > Raw Telemetry`)
2. Cross-reference the VMI readings against the treatment events. A treatment should produce a VMI drop within 7-14 days.
3. If the VMI doesn't drop after treatment, either the treatment failed or the data was entered retroactively. Look at the `event_created` vs `timestamp` fields. If `event_created` is weeks after `timestamp`, 눈썹을 올리세요.
4. Check hive weight trends. A colony dying from varroa will show weight loss in the weeks before collapse. If the VMI was GREEN and the colony died, something doesn't add up.

<!-- TODO: add the section about how to request a formal data audit from us. blocked since March 14 because legal hasn't approved the template. CR-2291 -->

---

### Section 6: Known Issues (as of v2.3)

- **Weight sensor drift**: Nodes installed before firmware v1.6.0 have a known drift of up to ±300g over 90 days. Don't penalize a beekeeper for this. We're pushing v1.8.3 which auto-corrects.
- **Timestamp timezone bug**: Reports generated between 2024-01-15 and 2024-02-03 have UTC timestamps stored as local time. All affected reports have been flagged with `known_issue: TZ_OFFSET_BUG`. Add 1-2 hours depending on timezone when reading these.
- **Manual VMI entries always show `measurement_method: null`**: This is a display bug. The actual method is logged internally. Not great, I know.

---

### Contact

Technical issues during an audit: **support@varroa-ops.io** — response within 4h on business days, longer on weekends omdat we klein zijn.

Regulatory disputes: **compliance@varroa-ops.io**

If something is on fire: Tobias, +31 6 — actually don't publish this here. Remove before release.

---

*VarroaOps Inspector Guide — last revised 2024-11-09 by T. Bergmann*
*Do not distribute to beekeepers. This is for inspectors only.*