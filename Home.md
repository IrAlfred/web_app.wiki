Welcome to the web_app wiki!

# Comprehensive review of to/cc/bcc when reply/reply-to-all/forward in all possible contexts


| #  | Scenario | Original Email Fields | Action | Resulting To/CC/BCC Fields | State |
|----|----------|------------------------|--------|-----------------------------|--------|
| 1  | Basic reply | To: alfred@example.com(me)<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 2  | Reply when other in To | To: lucas@example.com, alfred@example.com(me)<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 3  | Reply with CC | To: lucas@example.com, alfred@example.com(me)<br>CC: bob@example.com<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 4  | Reply with me in CC | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com(me)<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 5  | Reply All when other in To | To: lucas@example.com, alfred@example.com(me)<br>From: alice@example.com | Reply All | - | ✅ Working |
| 6  | Reply All when other in CC | To: alfred@example.com(me)<br>Cc:  lucas@example.com<br>From: alice@example.com | Reply All | - | ✅ Working |
| 7  | Reply All with CC | To: lucas@example.com, alfred@example.com(me)<br>CC: bob@example.com<br>From: alice@example.com | Reply All | To: - | ✅ Working |
| 8  | Reply All with me in CC | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com(me)<br>From: alice@example.com | Reply All | To: - | ✅ Working |
| 6  | Reply All when other in Bcc | To: alfred@example.com(me)<br>Cc:  lucas@example.com<br>Bcc: patrick@example.com <br>From: alice@example.com | Reply All | - | ✅ Working |
| 7  | Reply All with CC | To: lucas@example.com, alfred@example.com(me)<br>CC: bob@example.com<br>From: alice@example.com | Reply All | To: - | ✅ Working |
| 8  | Reply All with me in CC | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com(me)<br>From: alice@example.com | Reply All | To: - | ✅ Working |
| 4  | Reply All includes others | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com<br>From: alice@example.com | Reply All | To: alice@example.com<br>CC: bob@example.com, alfred@example.com | ✅ Working |
| 5  | Reply to DL | To: team@example.com (lucas@example.com is a member)<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 6  | Reply All to DL | To: team@example.com<br>From: alice@example.com | Reply All | To: alice@example.com<br>CC: team@example.com | ✅ Working |
| 7  | You were BCC'ed | To: lucas@example.com<br>CC: bob@example.com<br>BCC: alfred@example.com (you) | Reply | To: alice@example.com | ✅ Working |
| 8  | Reply All when BCC’ed | To: lucas@example.com<br>CC: bob@example.com<br>BCC: alfred@example.com (you) | Reply All | To: alice@example.com | ✅ Working |
| 9  | Multiple BCCs (you in To) | To: lucas@example.com<br>BCC: bob@example.com, alfred@example.com | Reply All | To: alice@example.com | ✅ Working |
| 10 | Forward email | Any | Forward | To: *(empty)* | ✅ Working |
| 11 | Forward DL email | To: team@example.com | Forward | To: *(empty)* | ✅ Working |
| 12 | Reply All with only BCCs | To: *(hidden)*<br>BCC: lucas@example.com | Reply All | To: alice@example.com | ✅ Working |
| 13 | Simple message to you only | To: lucas@example.com | Reply All | To: alice@example.com | ✅ Working |
| 14 | Sent to you + your alias | To: lucas@example.com, l.ross@example.com | Reply All | To: alice@example.com<br>CC: l.ross@example.com *(may dedupe)* | 🧪 In Progress |
| 15 | International/external emails | To: lucas@example.com, 外部@external.com | Reply All | To: alice@example.com<br>CC: 外部@external.com | ✅ Working |
| 16 | Email from self | To: lucas@example.com<br>From: lucas@example.com | Reply | To: lucas@example.com *(optional)* | ❌ Needs Review |
| 17 | No-reply sender | From: no-reply@example.com | Reply | Warn/block reply | ✅ Working |
| 18 | Multiple aliases of same person | To: lucas@example.com, l.ross@example.com | Reply All | CC deduplicated | 🧪 In Progress |
| 19 | Threaded message | Multiple people added over thread | Reply All | Latest visible To/CC minus self | 🧪 In Progress |
| 20 | Reply-To header set | From: alice@example.com<br>Reply-To: bob@example.com | Reply | To: bob@example.com | ✅ Working |
| 21 | Sent by delegate | From: manager@example.com (on behalf of alice@example.com) | Reply | To: alice@example.com or Reply-To | ❌ Not Implemented |
| 22 | Redacted recipients | Partial To/CC list shown | Reply All | To/CC includes only visible entries | ✅ Working |
23 | Group with (me) and others | To: team1@example.com (includes lucas@example.com (me), bob@example.com)<br>From: alice@example.com | Reply All | To: alice@example.com<br>CC: team1@example.com | ✅ Working |
| 24 | Group in To + individual in CC (me in group) | To: team2@example.com (includes lucas@example.com (me))<br>CC: bob@example.com | Reply All | To: alice@example.com<br>CC: team2@example.com, bob@example.com | ✅ Working |
| 25 | Multiple group addresses (me in both) | To: teamA@example.com, teamB@example.com (lucas@example.com (me) in both)<br>From: alice@example.com | Reply All | To: alice@example.com<br>CC: teamA@example.com, teamB@example.com | 🧪 In Progress |
| 26 | Forward email with attachment | To: lucas@example.com (me)<br>Attachment included<br>From: alice@example.com | Forward | To: *(empty)*<br>Attachment included | ✅ Working |
| 27 | Forward inline message | To: lucas@example.com (me)<br>From: alice@example.com | Forward (inline) | To: *(empty)*<br>Quoted inline | ✅ Working |
| 28 | Resent email | Resent-From: bob@example.com<br>From: alice@example.com<br>To: lucas@example.com (me) | Reply | To: bob@example.com (preferred) | ❌ Not Implemented |
| 29 | Calendar invite | From: alice@example.com<br>To: lucas@example.com (me)<br>Type: calendar invite | Reply | To: alice@example.com | ✅ Working |
| 30 | System-generated notification | From: system@example.com<br>To: lucas@example.com (me) | Reply | Block / Warn or To: system@example.com | ✅ Working |
| 31 | To (me), CC same address | To: lucas@example.com (me)<br>CC: lucas@example.com (me) | Reply All | To: alice@example.com | ✅ Working (deduped) |
| 32 | Mixed visibility group | To: team@example.com<br>CC: bob@example.com, lucas@example.com (me)<br>From: alice@example.com | Reply All | To: alice@example.com<br>CC: team@example.com, bob@example.com | ✅ Working |

---
