root@rspamd:\~# cat configdump.txt

arc {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

ARC_ALLOW {

score = -1.0;

description = \"ARC checks success\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

ARC_REJECT {

score = 1.0;

description = \"ARC checks failed\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

ARC_NA {

score = 0.0;

description = \"ARC signature absent\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

ARC_INVALID {

score = 0.500000;

description = \"ARC structure invalid\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

ARC_CHECK {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

ARC_DNSFAIL {

score = 0.0;

description = \"ARC DNS error\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

ARC_SIGNED {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

}

}

rbl {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

description = \"IP DNS lists\";

symbols {

RBL_SENDERSCORE_SUS_ATT_NA_BOT {

score = 1.500000;

description = \"From address is listed in SenderScore RPBL - suspect_attachments+noauth+botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_SENDERSCORE_REPUT_0 {

score = 4.0;

description = \"SenderScore Reputation: Very Bad (0-9).\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_SENDERSCORE_REPUT_2 {

score = 3.0;

description = \"SenderScore Reputation: Bad (20-29).\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

SURBL_HASHBL_CRACKED {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RECEIVED_SPAMHAUS_BLOCKED {

score = 0.0;

description = \"You are exceeding the query limit, please see https://www.spamhaus.org/returnc/vol/\";

disabled = false;

one_shot = false;

extra_groups \[

\"spamhaus\",

\"blocked\",

\]

}

RBL_SENDERSCORE_PRST_NA {

score = 2.0;

description = \"From address is listed in SenderScore RPBL - pristine+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RECEIVED_SPAMHAUS {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RECEIVED_SPAMHAUS_CSS {

score = 1.0;

description = \"Received address is listed in Spamhaus CSS\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\]

}

DWL_DNSWL_BLOCKED {

score = 0.0;

description = \"https://www.dnswl.org: Resolver blocked due to excessive queries (DWL)\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\"blocked\",

\]

}

RBL_SENDERSCORE_UNKNOWN {

score = 0.0;

description = \"Unrecognised result from SenderScore RPBL\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RBL_VIRUSFREE_BOTNET {

score = 2.0;

description = \"From address is listed in virusfree.cz BL\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

DWL_DNSWL_HI {

score = -3.500000;

description = \"Message has a valid dkim signature originated from domain listed at https://www.dnswl.org, high trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\]

}

RSPAMD_URIBL {

score = 4.500000;

description = \"Rspamd uribl, bl.rspamd.com\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rspamdbl\",

\]

}

RBL_SPAMHAUS_BLOCKED {

score = 0.0;

description = \"You are exceeding the query limit, please see https://www.spamhaus.org/returnc/vol/\";

disabled = false;

one_shot = false;

extra_groups \[

\"spamhaus\",

\"blocked\",

\]

}

RBL_MAILSPIKE_BAD {

score = 1.0;

description = \"From address is listed in Mailspike RBL - bad reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"mailspike\",

\]

}

RBL_SPAMHAUS_SBL {

score = 4.0;

description = \"From address is listed in Spamhaus SBL\";

disabled = false;

one_shot = false;

extra_groups \[

\"spamhaus\",

\]

}

RECEIVED_BLOCKLISTDE {

score = 3.0;

description = \"Received address is listed in Blocklist (https://www.blocklist.de/)\";

disabled = false;

one_shot = true;

extra_groups \[

\"blocklistde\",

\]

}

DBL_BLOCKED_OPENRESOLVER {

score = 0.0;

description = \"You are querying Spamhaus from an open resolver, please see https://www.spamhaus.org/returnc/pub/\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\"blocked\",

\]

}

RBL_SENDERSCORE_BLOCKED {

score = 0.0;

description = \"Excessive number of queries to SenderScore RPBL, more info: https://knowledge.validity.com/hc/en-us/articles/20961730681243\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\"blocked\",

\]

}

RBL_SENDERSCORE_REPUT_4 {

score = 2.0;

description = \"SenderScore Reputation: Bad (40-49).\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_SENDERSCORE_SUS_ATT_PRST_NA_BOT {

score = 3.500000;

description = \"From address is listed in SenderScore RPBL - suspect_attachments+pristine+noauth+botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_SENDERSCORE_SUS_ATT {

score = 1.0;

description = \"From address is listed in SenderScore RPBL - suspect_attachments\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_SENDERSCORE_REPUT_8 {

score = 0.0;

description = \"SenderScore Reputation: Neutral (80-89).\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_SPAMHAUS_BLOCKED_OPENRESOLVER {

score = 0.0;

description = \"You are querying Spamhaus from an open resolver, please see https://www.spamhaus.org/returnc/pub/\";

disabled = false;

one_shot = false;

extra_groups \[

\"spamhaus\",

\"blocked\",

\]

}

RCVD_IN_DNSWL_MED {

score = -0.200000;

description = \"Sender listed at https://www.dnswl.org, medium trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\]

}

DWL_DNSWL_NONE {

score = 0.0;

description = \"Message has a valid dkim signature originated from domain listed at https://www.dnswl.org, no trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\]

}

MSBL_EBL {

score = 7.500000;

description = \"MSBL emailbl (https://www.msbl.org/)\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"ebl\",

\]

}

RBL_SPAMHAUS_XBL {

score = 4.0;

description = \"From address is listed in Spamhaus XBL\";

disabled = false;

one_shot = false;

extra_groups \[

\"spamhaus\",

\]

}

RBL_SENDERSCORE_SUS_ATT_NA {

score = 1.0;

description = \"From address is listed in SenderScore RPBL - suspect_attachments+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_SENDERSCORE_PRST_BOT {

score = 3.0;

description = \"From address is listed in SenderScore RPBL - pristine+botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

SURBL_HASHBL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RBL_SENDERSCORE_PRST_NA_BOT {

score = 3.0;

description = \"From address is listed in SenderScore RPBL - pristine+noauth+botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RECEIVED_SPAMHAUS_SBL {

score = 3.0;

description = \"Received address is listed in Spamhaus SBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\]

}

RWL_MAILSPIKE_POSSIBLE {

score = 0.0;

description = \"From address is listed in Mailspike RWL - possibly legit\";

disabled = false;

one_shot = false;

extra_groups \[

\"mailspike\",

\]

}

RCVD_IN_DNSWL_HI {

score = -0.500000;

description = \"Sender listed at https://www.dnswl.org, high trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\]

}

RBL_SPAMHAUS_PBL {

score = 2.0;

description = \"From address is listed in Spamhaus PBL\";

disabled = false;

one_shot = false;

extra_groups \[

\"spamhaus\",

\]

}

DWL_DNSWL_LOW {

score = -1.0;

description = \"Message has a valid dkim signature originated from domain listed at https://www.dnswl.org, low trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\]

}

RBL_SENDERSCORE_REPUT_BLOCKED {

score = 0.0;

description = \"Excessive number of queries to SenderScore RPBL, more info: https://knowledge.validity.com/hc/en-us/articles/20961730681243\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\"blocked\",

\]

}

RBL_SENDERSCORE_REPUT_7 {

score = 0.500000;

description = \"SenderScore Reputation: Bad (70-79).\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

SURBL_HASHBL_MALWARE {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

DBL_ABUSE_MALWARE {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit malware\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\]

}

RBL_BLOCKLISTDE {

score = 4.0;

description = \"From address is listed in Blocklist (https://www.blocklist.de/)\";

disabled = false;

one_shot = false;

extra_groups \[

\"blocklistde\",

\]

}

DBL_SPAM {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as spam\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\]

}

ABUSE_SURBL {

score = 5.0;

description = \"A domain in the message is listed in SURBL as abused\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"surblorg\",

\]

}

DBL_MALWARE {

score = 7.500000;

description = \"A domain in the message is listed in Spamhaus DBL as malware\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\]

}

SURBL_HASHBL_PHISH {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RECEIVED_SPAMHAUS_DROP {

score = 6.0;

description = \"Received address is listed in Spamhaus DROP\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\]

}

RBL_SENDERSCORE_SCORE_NA {

score = 2.0;

description = \"From address is listed in SenderScore RPBL - sender_score+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

DBL_ABUSE_REDIR {

score = 5.0;

description = \"A domain in the message is listed in Spamhaus DBL as spammed redirector domain\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\]

}

CT_SURBL {

score = 0.0;

description = \"A domain in the message is listed in SURBL as a clicktracker\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"surblorg\",

\]

}

SEM_URIBL_FRESH15_UNKNOWN {

score = 0.0;

description = \"Unrecognised result from Spameatingmonkey Fresh15 URIBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"sem\",

\]

}

RBL_SENDERSCORE_SCORE_SUS_ATT_NA {

score = 3.0;

description = \"From address is listed in SenderScore RPBL - sender_score+suspect_attachments+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RECEIVED_SPAMHAUS_XBL {

score = 1.0;

description = \"Received address is listed in Spamhaus XBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\]

}

DBL_BLOCKED {

score = 0.0;

description = \"You are exceeding the query limit, please see https://www.spamhaus.org/returnc/vol/\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\"blocked\",

\]

}

RWL_MAILSPIKE_GOOD {

score = -0.100000;

description = \"From address is listed in Mailspike RWL - good reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"mailspike\",

\]

}

RBL_SENDERSCORE_SCORE_PRST {

score = 4.0;

description = \"From address is listed in SenderScore RPBL - sender_score+pristine\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_MAILSPIKE_VERYBAD {

score = 1.500000;

description = \"From address is listed in Mailspike RBL - very bad reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"mailspike\",

\]

}

RBL_SEM_IPV6 {

score = 1.0;

description = \"From address is listed in Spameatingmonkey RBL (IPv6)\";

disabled = false;

one_shot = false;

extra_groups \[

\"sem\",

\]

}

MW_SURBL_MULTI {

score = 7.500000;

description = \"A domain in the message is listed in SURBL as malware\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"surblorg\",

\]

}

RBL_SENDERSCORE_NA {

score = 0.0;

description = \"From address is listed in SenderScore RPBL - noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_SENDERSCORE_REPUT_9 {

score = -1.0;

description = \"SenderScore Reputation: Good (90-100).\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

URIBL_BLOCKED {

score = 0.0;

description = \"URIBL.com: query refused, likely due to policy/overusage\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"uribl\",

\"blocked\",

\]

}

URIBL_GREY {

score = 2.500000;

description = \"A domain in the message is listed in URIBL.com grey\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"uribl\",

\]

}

RCVD_IN_DNSWL_LOW {

score = -0.100000;

description = \"Sender listed at https://www.dnswl.org, low trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\]

}

DBL_ABUSE_PHISH {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit phish\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\]

}

RCVD_IN_DNSWL_NONE {

score = 0.0;

description = \"Sender listed at https://www.dnswl.org, no trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\]

}

RBL_SENDERSCORE_SCORE_PRST_NA {

score = 4.0;

description = \"From address is listed in SenderScore RPBL - sender_score+pristine+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

DM_SURBL {

score = 0.0;

description = \"A domain in the message is listed in SURBL as belonging to a disposable email service\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"surblorg\",

\]

}

RBL_SENDERSCORE_REPUT_1 {

score = 3.500000;

description = \"SenderScore Reputation: Bad (10-19).\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_SENDERSCORE_BOT {

score = 2.0;

description = \"From address is listed in SenderScore RPBL - botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_VIRUSFREE_UNKNOWN {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

SURBL_HASHBL_ABUSE {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RWL_MAILSPIKE_NEUTRAL {

score = 0.0;

description = \"Neutral result from Mailspike\";

disabled = false;

one_shot = false;

extra_groups \[

\"mailspike\",

\]

}

SEM_URIBL_UNKNOWN {

score = 0.0;

description = \"Unrecognised result from Spameatingmonkey URIBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"sem\",

\]

}

DBL_ABUSE {

score = 5.0;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit spam\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\]

}

RBL_SENDERSCORE_REPUT_6 {

score = 1.0;

description = \"SenderScore Reputation: Bad (60-69).\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

SEM_URIBL {

score = 3.500000;

description = \"A domain in the message is listed in Spameatingmonkey URIBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"sem\",

\]

}

URIBL_RED {

score = 0.500000;

description = \"A domain in the message is listed in URIBL.com red\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"uribl\",

\]

}

RECEIVED_SPAMHAUS_PBL {

score = 0.0;

description = \"Received address is listed in Spamhaus PBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\]

}

MSBL_EBL_GREY {

score = 0.500000;

description = \"MSBL emailbl grey list (https://www.msbl.org/)\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"ebl\",

\]

}

RBL_SENDERSCORE_REPUT_5 {

score = 1.500000;

description = \"SenderScore Reputation: Bad (50-59).\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_MAILSPIKE_WORST {

score = 2.0;

description = \"From address is listed in Mailspike RBL - worst possible reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"mailspike\",

\]

}

DBL_ABUSE_BOTNET {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit botnet C&C\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\]

}

RBL_SENDERSCORE_SUS_ATT_PRST_NA {

score = 3.0;

description = \"From address is listed in SenderScore RPBL - suspect_attachments+pristine+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

DWL_DNSWL {

score = 0.0;

description = \"Unrecognised result from https://www.dnswl.org (DWL)\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\]

}

RBL_SPAMHAUS_CSS {

score = 2.0;

description = \"From address is listed in Spamhaus CSS\";

disabled = false;

one_shot = false;

extra_groups \[

\"spamhaus\",

\]

}

RBL_SENDERSCORE_PRST {

score = 2.0;

description = \"From address is listed in SenderScore RPBL - pristine\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

DWL_DNSWL_MED {

score = -2.0;

description = \"Message has a valid dkim signature originated from domain listed at https://www.dnswl.org, medium trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\]

}

RBL_SPAMHAUS_DROP {

score = 7.0;

description = \"From address is listed in Spamhaus DROP\";

disabled = false;

one_shot = false;

extra_groups \[

\"spamhaus\",

\]

}

RBL_SENDERSCORE_REPUT_UNKNOWN {

score = 0.0;

description = \"Unrecognized result from SenderScore Reputation list.\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

DBL {

score = 0.0;

description = \"Unrecognised result from Spamhaus DBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\]

}

MAILSPIKE {

score = 0.0;

description = \"Unrecognised result from Mailspike\";

disabled = false;

one_shot = false;

extra_groups \[

\"mailspike\",

\]

}

RBL_SENDERSCORE_SCORE {

score = 2.0;

description = \"From address is listed in SenderScore RPBL - sender_score\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

RBL_SPAMHAUS {

score = 0.0;

description = \"Unrecognised result from Spamhaus ZEN\";

disabled = false;

one_shot = false;

extra_groups \[

\"spamhaus\",

\]

}

DNSWL_BLOCKED {

score = 0.0;

description = \"https://www.dnswl.org: Resolver blocked due to excessive queries\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\"blocked\",

\]

}

RCVD_IN_DNSWL {

score = 0.0;

description = \"Unrecognised result from https://www.dnswl.org\";

disabled = false;

one_shot = false;

extra_groups \[

\"dnswl\",

\]

}

RWL_MAILSPIKE_VERYGOOD {

score = -0.200000;

description = \"From address is listed in Mailspike RWL - very good reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"mailspike\",

\]

}

RECEIVED_SPAMHAUS_BLOCKED_OPENRESOLVER {

score = 0.0;

description = \"You are querying Spamhaus from an open resolver, please see https://www.spamhaus.org/returnc/pub/\";

disabled = false;

one_shot = false;

extra_groups \[

\"spamhaus\",

\"blocked\",

\]

}

RBL_SENDERSCORE_REPUT_3 {

score = 2.500000;

description = \"SenderScore Reputation: Bad (30-39).\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

SURBL_BLOCKED {

score = 0.0;

description = \"SURBL: query blocked by policy/overusage\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"surblorg\",

\"blocked\",

\]

}

SURBL_HASHBL_EMAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RBL_SEM {

score = 1.0;

description = \"From address is listed in Spameatingmonkey RBL\";

disabled = false;

one_shot = false;

extra_groups \[

\"sem\",

\]

}

RWL_MAILSPIKE_EXCELLENT {

score = -0.400000;

description = \"From address is listed in Mailspike RWL - excellent reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"mailspike\",

\]

}

SEM_URIBL_FRESH15 {

score = 3.0;

description = \"A domain in the message is listed in Spameatingmonkey Fresh15 URIBL (registered in the past 15 days, .AERO,.BIZ,.COM,.INFO,.NAME,.NET,.PRO,.SK,.TEL,.US only)\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"sem\",

\]

}

URIBL_MULTI {

score = 0.0;

description = \"Unrecognised result from URIBL.com\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"uribl\",

\]

}

RSPAMD_EMAILBL {

score = 2.500000;

description = \"Rspamd emailbl, bl.rspamd.com\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rspamdbl\",

\]

}

CRACKED_SURBL {

score = 5.0;

description = \"A domain in the message is listed in SURBL as cracked\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"surblorg\",

\]

}

DBL_PHISH {

score = 7.500000;

description = \"A domain in the message is listed in Spamhaus DBL as phishing\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\]

}

URIBL_BLACK {

score = 7.500000;

description = \"A domain in the message is listed in URIBL.com black\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"uribl\",

\]

}

SURBL_MULTI {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RBL_SENDERSCORE_NA_BOT {

score = 1.0;

description = \"From address is listed in SenderScore RPBL - noauth+botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"senderscore\",

\]

}

DBL_PROHIBIT {

score = 0.0;

description = \"DBL uribl IP queries prohibited!\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\]

}

DBL_BOTNET {

score = 7.500000;

description = \"A domain in the message is listed in Spamhaus DBL as botnet C&C\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\]

}

PH_SURBL_MULTI {

score = 7.500000;

description = \"A domain in the message is listed in SURBL as phishing\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"surblorg\",

\"phishing\",

\]

}

}

}

dmarc {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

DMARC_POLICY_ALLOW {

score = -0.500000;

description = \"DMARC permit policy\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

BLACKLIST_DMARC {

score = 6.0;

description = \"Mail comes from the whitelisted domain and has failed DMARC and DKIM policies\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\"spf\",

\"dkim\",

\]

}

DMARC_POLICY_REJECT {

score = 2.0;

description = \"DMARC reject policy\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

DMARC_POLICY_ALLOW_WITH_FAILURES {

score = -0.500000;

description = \"DMARC permit policy with DKIM/SPF failure\";

disabled = false;

one_shot = true;

extra_groups \[

\"policies\",

\"composite\",

\]

}

DMARC_POLICY_SOFTFAIL {

score = 0.100000;

description = \"DMARC failed\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

WHITELIST_DMARC {

score = -7.0;

description = \"Mail comes from the whitelisted domain and has valid DMARC and DKIM policies\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\"spf\",

\"dkim\",

\]

}

DMARC_NA {

score = 0.0;

description = \"No DMARC record\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

DMARC_POLICY_QUARANTINE {

score = 1.500000;

description = \"DMARC quarantine policy\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

DMARC_DNSFAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

DMARC_BAD_POLICY {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

}

}

dnswl {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

RCVD_IN_DNSWL_MED {

score = -0.200000;

description = \"Sender listed at https://www.dnswl.org, medium trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RCVD_IN_DNSWL_LOW {

score = -0.100000;

description = \"Sender listed at https://www.dnswl.org, low trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RCVD_IN_DNSWL_NONE {

score = 0.0;

description = \"Sender listed at https://www.dnswl.org, no trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

DWL_DNSWL {

score = 0.0;

description = \"Unrecognised result from https://www.dnswl.org (DWL)\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RCVD_IN_DNSWL {

score = 0.0;

description = \"Unrecognised result from https://www.dnswl.org\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

DNSWL_BLOCKED {

score = 0.0;

description = \"https://www.dnswl.org: Resolver blocked due to excessive queries\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"blocked\",

\]

}

DWL_DNSWL_BLOCKED {

score = 0.0;

description = \"https://www.dnswl.org: Resolver blocked due to excessive queries (DWL)\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"blocked\",

\]

}

RCVD_IN_DNSWL_HI {

score = -0.500000;

description = \"Sender listed at https://www.dnswl.org, high trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

DWL_DNSWL_LOW {

score = -1.0;

description = \"Message has a valid dkim signature originated from domain listed at https://www.dnswl.org, low trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

DWL_DNSWL_NONE {

score = 0.0;

description = \"Message has a valid dkim signature originated from domain listed at https://www.dnswl.org, no trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

DWL_DNSWL_HI {

score = -3.500000;

description = \"Message has a valid dkim signature originated from domain listed at https://www.dnswl.org, high trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

DWL_DNSWL_MED {

score = -2.0;

description = \"Message has a valid dkim signature originated from domain listed at https://www.dnswl.org, medium trust\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

}

}

statistics {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

description = \"Statistical symbols\";

symbols {

BAYES_SPAM {

score = 5.100000;

description = \"Message probably spam, probability: \";

disabled = false;

one_shot = false;

extra_groups \[\]

}

BAYES_HAM {

score = -3.0;

description = \"Message probably ham, probability: \";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

dkim {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

R_DKIM_ALLOW {

score = -0.200000;

description = \"DKIM verification succeed\";

disabled = false;

one_shot = true;

extra_groups \[

\"policies\",

\]

}

WHITELIST_DKIM {

score = -1.0;

description = \"Mail comes from the whitelisted domain and has a valid DKIM signature\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\]

}

R_DKIM_REJECT {

score = 1.0;

description = \"DKIM verification failed\";

disabled = false;

one_shot = true;

extra_groups \[

\"policies\",

\]

}

WHITELIST_SPF_DKIM {

score = -3.0;

description = \"Mail comes from the whitelisted domain and has valid SPF and DKIM policies\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\"spf\",

\]

}

BLACKLIST_DMARC {

score = 6.0;

description = \"Mail comes from the whitelisted domain and has failed DMARC and DKIM policies\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\"dmarc\",

\"spf\",

\]

}

R_DKIM_TEMPFAIL {

score = 0.0;

description = \"DKIM verification soft-failed\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

DKIM_CHECK {

score = 0.0;

description = \"DKIM check callback\";

disabled = false;

one_shot = true;

extra_groups \[

\"policies\",

\]

}

BLACKLIST_DKIM {

score = 2.0;

description = \"Mail comes from the whitelisted domain and has non-valid DKIM signature\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\]

}

R_DKIM_PERMFAIL {

score = 0.0;

description = \"DKIM verification hard-failed (invalid)\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

BLACKLIST_SPF_DKIM {

score = 3.0;

description = \"Mail comes from the whitelisted domain and has no valid SPF policy or a bad DKIM signature\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\"spf\",

\]

}

R_DKIM_NA {

score = 0.0;

description = \"Missing DKIM signature\";

disabled = false;

one_shot = true;

extra_groups \[

\"policies\",

\]

}

DKIM_SIGNED {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

DKIM_TRACE {

score = 0.0;

description = \"DKIM trace symbol\";

disabled = false;

one_shot = true;

extra_groups \[

\"policies\",

\]

}

WHITELIST_DMARC {

score = -7.0;

description = \"Mail comes from the whitelisted domain and has valid DMARC and DKIM policies\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\"dmarc\",

\"spf\",

\]

}

}

}

sem {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

SEM_URIBL_FRESH15_UNKNOWN {

score = 0.0;

description = \"Unrecognised result from Spameatingmonkey Fresh15 URIBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

SEM_URIBL_FRESH15 {

score = 3.0;

description = \"A domain in the message is listed in Spameatingmonkey Fresh15 URIBL (registered in the past 15 days, .AERO,.BIZ,.COM,.INFO,.NAME,.NET,.PRO,.SK,.TEL,.US only)\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

SEM_URIBL {

score = 3.500000;

description = \"A domain in the message is listed in Spameatingmonkey URIBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

RBL_SEM {

score = 1.0;

description = \"From address is listed in Spameatingmonkey RBL\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SEM_IPV6 {

score = 1.0;

description = \"From address is listed in Spameatingmonkey RBL (IPv6)\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

SEM_URIBL_UNKNOWN {

score = 0.0;

description = \"Unrecognised result from Spameatingmonkey URIBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

}

}

policies {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

description = \"SPF, DKIM, DMARC, ARC\";

symbols {

R_SPF_NA {

score = 0.0;

description = \"Missing SPF record\";

disabled = false;

one_shot = true;

extra_groups \[

\"spf\",

\]

}

R_DKIM_TEMPFAIL {

score = 0.0;

description = \"DKIM verification soft-failed\";

disabled = false;

one_shot = false;

extra_groups \[

\"dkim\",

\]

}

DMARC_POLICY_SOFTFAIL {

score = 0.100000;

description = \"DMARC failed\";

disabled = false;

one_shot = false;

extra_groups \[

\"dmarc\",

\]

}

ARC_ALLOW {

score = -1.0;

description = \"ARC checks success\";

disabled = false;

one_shot = false;

extra_groups \[

\"arc\",

\]

}

ARC_SIGNED {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"arc\",

\]

}

R_SPF_ALLOW {

score = -0.200000;

description = \"SPF verification allows sending\";

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\]

}

R_DKIM_NA {

score = 0.0;

description = \"Missing DKIM signature\";

disabled = false;

one_shot = true;

extra_groups \[

\"dkim\",

\]

}

DMARC_BAD_POLICY {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"dmarc\",

\]

}

SPF_CHECK {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\]

}

DMARC_NA {

score = 0.0;

description = \"No DMARC record\";

disabled = false;

one_shot = false;

extra_groups \[

\"dmarc\",

\]

}

DMARC_POLICY_ALLOW_WITH_FAILURES {

score = -0.500000;

description = \"DMARC permit policy with DKIM/SPF failure\";

disabled = false;

one_shot = true;

extra_groups \[

\"dmarc\",

\"composite\",

\]

}

R_SPF_PLUSALL {

score = 4.0;

description = \"SPF record allows to send from any IP\";

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\]

}

R_SPF_SOFTFAIL {

score = 0.0;

description = \"SPF verification soft-failed\";

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\]

}

ARC_INVALID {

score = 0.500000;

description = \"ARC structure invalid\";

disabled = false;

one_shot = false;

extra_groups \[

\"arc\",

\]

}

DMARC_DNSFAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"dmarc\",

\]

}

R_DKIM_PERMFAIL {

score = 0.0;

description = \"DKIM verification hard-failed (invalid)\";

disabled = false;

one_shot = false;

extra_groups \[

\"dkim\",

\]

}

DKIM_TRACE {

score = 0.0;

description = \"DKIM trace symbol\";

disabled = false;

one_shot = true;

extra_groups \[

\"dkim\",

\]

}

DMARC_POLICY_ALLOW {

score = -0.500000;

description = \"DMARC permit policy\";

disabled = false;

one_shot = false;

extra_groups \[

\"dmarc\",

\]

}

DKIM_CHECK {

score = 0.0;

description = \"DKIM check callback\";

disabled = false;

one_shot = true;

extra_groups \[

\"dkim\",

\]

}

ARC_DNSFAIL {

score = 0.0;

description = \"ARC DNS error\";

disabled = false;

one_shot = false;

extra_groups \[

\"arc\",

\]

}

ARC_REJECT {

score = 1.0;

description = \"ARC checks failed\";

disabled = false;

one_shot = false;

extra_groups \[

\"arc\",

\]

}

R_SPF_PERMFAIL {

score = 0.0;

description = \"SPF record is malformed or persistent DNS error\";

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\]

}

ARC_NA {

score = 0.0;

description = \"ARC signature absent\";

disabled = false;

one_shot = false;

extra_groups \[

\"arc\",

\]

}

R_SPF_NEUTRAL {

score = 0.0;

description = \"SPF policy is neutral\";

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\]

}

DMARC_POLICY_QUARANTINE {

score = 1.500000;

description = \"DMARC quarantine policy\";

disabled = false;

one_shot = false;

extra_groups \[

\"dmarc\",

\]

}

R_SPF_FAIL {

score = 1.0;

description = \"SPF verification failed\";

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\]

}

R_SPF_DNSFAIL {

score = 0.0;

description = \"SPF DNS failure\";

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\]

}

DMARC_POLICY_REJECT {

score = 2.0;

description = \"DMARC reject policy\";

disabled = false;

one_shot = false;

extra_groups \[

\"dmarc\",

\]

}

R_DKIM_ALLOW {

score = -0.200000;

description = \"DKIM verification succeed\";

disabled = false;

one_shot = true;

extra_groups \[

\"dkim\",

\]

}

R_DKIM_REJECT {

score = 1.0;

description = \"DKIM verification failed\";

disabled = false;

one_shot = true;

extra_groups \[

\"dkim\",

\]

}

DKIM_SIGNED {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"dkim\",

\]

}

ARC_CHECK {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"arc\",

\]

}

}

}

surbl {

public = false;

disabled = false;

one_shot = false;

max_score = 12.500000;

min_score = null;

description = \"URL DNS lists\";

symbols {

DBL_BLOCKED {

score = 0.0;

description = \"You are exceeding the query limit, please see https://www.spamhaus.org/returnc/vol/\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"blocked\",

\"rbl\",

\]

}

DBL_ABUSE_BOTNET {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit botnet C&C\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"rbl\",

\]

}

DBL_PROHIBIT {

score = 0.0;

description = \"DBL uribl IP queries prohibited!\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"rbl\",

\]

}

SPAMHAUS_ZEN_URIBL {

score = 0.0;

description = \"Unrecognised result from Spamhaus ZEN URIBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\]

}

MSBL_EBL {

score = 7.500000;

description = \"MSBL emailbl (https://www.msbl.org/)\";

disabled = false;

one_shot = true;

extra_groups \[

\"ebl\",

\"rbl\",

\]

}

DBL_ABUSE {

score = 5.0;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit spam\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"rbl\",

\]

}

PH_SURBL_MULTI {

score = 7.500000;

description = \"A domain in the message is listed in SURBL as phishing\";

disabled = false;

one_shot = true;

extra_groups \[

\"surblorg\",

\"phishing\",

\"rbl\",

\]

}

DBL_BOTNET {

score = 7.500000;

description = \"A domain in the message is listed in Spamhaus DBL as botnet C&C\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"rbl\",

\]

}

RSPAMD_EMAILBL {

score = 2.500000;

description = \"Rspamd emailbl, bl.rspamd.com\";

disabled = false;

one_shot = true;

extra_groups \[

\"rspamdbl\",

\"rbl\",

\]

}

SEM_URIBL_UNKNOWN {

score = 0.0;

description = \"Unrecognised result from Spameatingmonkey URIBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"sem\",

\"rbl\",

\]

}

DBL_BLOCKED_OPENRESOLVER {

score = 0.0;

description = \"You are querying Spamhaus from an open resolver, please see https://www.spamhaus.org/returnc/pub/\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"blocked\",

\"rbl\",

\]

}

CT_SURBL {

score = 0.0;

description = \"A domain in the message is listed in SURBL as a clicktracker\";

disabled = false;

one_shot = true;

extra_groups \[

\"surblorg\",

\"rbl\",

\]

}

SEM_URIBL {

score = 3.500000;

description = \"A domain in the message is listed in Spameatingmonkey URIBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"sem\",

\"rbl\",

\]

}

RSPAMD_URIBL {

score = 4.500000;

description = \"Rspamd uribl, bl.rspamd.com\";

disabled = false;

one_shot = true;

extra_groups \[

\"rspamdbl\",

\"rbl\",

\]

}

SEM_URIBL_FRESH15_UNKNOWN {

score = 0.0;

description = \"Unrecognised result from Spameatingmonkey Fresh15 URIBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"sem\",

\"rbl\",

\]

}

URIBL_SBL {

score = 6.500000;

description = \"A domain in the message body resolves to an IP listed in Spamhaus SBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\]

}

URIBL_BLACK {

score = 7.500000;

description = \"A domain in the message is listed in URIBL.com black\";

disabled = false;

one_shot = true;

extra_groups \[

\"uribl\",

\"rbl\",

\]

}

ABUSE_SURBL {

score = 5.0;

description = \"A domain in the message is listed in SURBL as abused\";

disabled = false;

one_shot = true;

extra_groups \[

\"surblorg\",

\"rbl\",

\]

}

DBL_ABUSE_REDIR {

score = 5.0;

description = \"A domain in the message is listed in Spamhaus DBL as spammed redirector domain\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"rbl\",

\]

}

URIBL_PBL {

score = 0.010000;

description = \"A domain in the message body resolves to an IP listed in Spamhaus PBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\]

}

DBL_ABUSE_PHISH {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit phish\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"rbl\",

\]

}

MSBL_EBL_GREY {

score = 0.500000;

description = \"MSBL emailbl grey list (https://www.msbl.org/)\";

disabled = false;

one_shot = true;

extra_groups \[

\"ebl\",

\"rbl\",

\]

}

DBL_SPAM {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as spam\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"rbl\",

\]

}

CRACKED_SURBL {

score = 5.0;

description = \"A domain in the message is listed in SURBL as cracked\";

disabled = false;

one_shot = true;

extra_groups \[

\"surblorg\",

\"rbl\",

\]

}

URIBL_GREY {

score = 2.500000;

description = \"A domain in the message is listed in URIBL.com grey\";

disabled = false;

one_shot = true;

extra_groups \[

\"uribl\",

\"rbl\",

\]

}

URIBL_RED {

score = 0.500000;

description = \"A domain in the message is listed in URIBL.com red\";

disabled = false;

one_shot = true;

extra_groups \[

\"uribl\",

\"rbl\",

\]

}

URIBL_DROP {

score = 5.0;

description = \"A domain in the message body resolves to an IP listed in Spamhaus DROP\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\]

}

DBL_PHISH {

score = 7.500000;

description = \"A domain in the message is listed in Spamhaus DBL as phishing\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"rbl\",

\]

}

URIBL_MULTI {

score = 0.0;

description = \"Unrecognised result from URIBL.com\";

disabled = false;

one_shot = true;

extra_groups \[

\"uribl\",

\"rbl\",

\]

}

DBL_ABUSE_MALWARE {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit malware\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"rbl\",

\]

}

DBL {

score = 0.0;

description = \"Unrecognised result from Spamhaus DBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"rbl\",

\]

}

DBL_MALWARE {

score = 7.500000;

description = \"A domain in the message is listed in Spamhaus DBL as malware\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\"rbl\",

\]

}

MW_SURBL_MULTI {

score = 7.500000;

description = \"A domain in the message is listed in SURBL as malware\";

disabled = false;

one_shot = true;

extra_groups \[

\"surblorg\",

\"rbl\",

\]

}

URIBL_XBL {

score = 3.0;

description = \"A domain in the message body resolves to an IP listed in Spamhaus XBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\]

}

SEM_URIBL_FRESH15 {

score = 3.0;

description = \"A domain in the message is listed in Spameatingmonkey Fresh15 URIBL (registered in the past 15 days, .AERO,.BIZ,.COM,.INFO,.NAME,.NET,.PRO,.SK,.TEL,.US only)\";

disabled = false;

one_shot = true;

extra_groups \[

\"sem\",

\"rbl\",

\]

}

URIBL_SBL_CSS {

score = 5.0;

description = \"A domain in the message body resolves to an IP listed in Spamhaus CSS\";

disabled = false;

one_shot = true;

extra_groups \[

\"spamhaus\",

\]

}

DM_SURBL {

score = 0.0;

description = \"A domain in the message is listed in SURBL as belonging to a disposable email service\";

disabled = false;

one_shot = true;

extra_groups \[

\"surblorg\",

\"rbl\",

\]

}

URIBL_BLOCKED {

score = 0.0;

description = \"URIBL.com: query refused, likely due to policy/overusage\";

disabled = false;

one_shot = true;

extra_groups \[

\"uribl\",

\"blocked\",

\"rbl\",

\]

}

SURBL_BLOCKED {

score = 0.0;

description = \"SURBL: query blocked by policy/overusage\";

disabled = false;

one_shot = true;

extra_groups \[

\"surblorg\",

\"blocked\",

\"rbl\",

\]

}

}

}

experimental {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

XM_UA_NO_VERSION {

score = 0.010000;

description = \"X-Mailer/User-Agent header has no version number\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

neural {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

NEURAL_SPAM {

score = 0.0;

description = \"Neural network SPAM\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

NEURAL_HAM {

score = 0.0;

description = \"Neural network HAM\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

multimap {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

DISPOSABLE_FROM {

score = 0.0;

description = \"From a Disposable e-mail address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

DISPOSABLE_CC {

score = 0.0;

description = \"To a disposable e-mail address\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

DISPOSABLE_TO {

score = 0.0;

description = \"To a disposable e-mail address\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FREEMAIL_ENVRCPT {

score = 0.0;

description = \"Envelope Recipient is a Freemail address\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FREEMAIL_TO {

score = 0.0;

description = \"To is a Freemail address\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

DISPOSABLE_REPLYTO {

score = 0.0;

description = \"Reply-To a disposable e-mail address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

DISPOSABLE_ENVFROM {

score = 0.0;

description = \"Envelope From is a Disposable e-mail address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FREEMAIL_FROM {

score = 0.0;

description = \"From is a Freemail address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FREEMAIL_CC {

score = 0.0;

description = \"To is a Freemail address\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FREEMAIL_MDN {

score = 0.0;

description = \"Disposition-Notification-To is a Freemail address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

DISPOSABLE_ENVRCPT {

score = 0.0;

description = \"Envelope Recipient is a Disposable e-mail address\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FREEMAIL_REPLYTO {

score = 0.0;

description = \"Reply-To is a Freemail address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FREEMAIL_ENVFROM {

score = 0.0;

description = \"Envelope From is a Freemail address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

REDIRECTOR_URL {

score = 0.0;

description = \"The presence of a redirector in the mail\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

DISPOSABLE_MDN {

score = 0.500000;

description = \"Disposition-Notification-To is a disposable e-mail address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

excessqp {

public = false;

disabled = false;

one_shot = false;

max_score = 2.400000;

min_score = null;

symbols {

CC_EXCESS_QP {

score = 1.200000;

description = \"Cc header is unnecessarily encoded in quoted-printable\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUBJ_EXCESS_QP {

score = 1.200000;

description = \"Subject header is unnecessarily encoded in quoted-printable\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

REPLYTO_EXCESS_QP {

score = 1.200000;

description = \"Reply-To header is unnecessarily encoded in quoted-printable\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FROM_EXCESS_QP {

score = 1.200000;

description = \"From header is unnecessarily encoded in quoted-printable\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

TO_EXCESS_QP {

score = 1.200000;

description = \"To header is unnecessarily encoded in quoted-printable\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

upstream_spam_filters {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

UNITEDINTERNET_SPAM {

score = 5.0;

description = \"United Internet says this message is spam\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

KLMS_SPAM {

score = 5.0;

description = \"Kaspersky Security for Mail Server says this message is spam\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MICROSOFT_SPAM {

score = 4.0;

description = \"Microsoft says the message is spam\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

PRECEDENCE_BULK {

score = 0.0;

description = \"Message marked as bulk\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SPAM_FLAG {

score = 5.0;

description = \"Message was already marked as spam\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

headers {

public = false;

disabled = false;

one_shot = false;

max_score = 8.0;

min_score = null;

description = \"Various headers checks\";

symbols {

FAKE_RECEIVED_smtp_yandex_ru {

score = 4.0;

description = \"Fake smtp.yandex.ru Received header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HEADER_RCONFIRM_MISMATCH {

score = 2.0;

description = \"Read confirmation address is different to from address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCPT_COUNT_ZERO {

score = 0.0;

description = \"No recipients\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MAILER_1C_8 {

score = 0.0;

description = \"Sent with 1C:Enterprise 8\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

REPTO_QUOTE_YAHOO {

score = 2.0;

description = \"Quoted Reply-To header from Yahoo (seems to be forged)\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

RCVD_COUNT_SEVEN {

score = 0.0;

description = \"Message has 7-11 Received headers\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCVD_COUNT_ZERO {

score = 0.0;

description = \"Message has no Received headers\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

SPOOF_DISPLAY_NAME {

score = 8.0;

description = \"Display name is being used to spoof and trick the recipient\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

TO_DN_EQ_ADDR_ALL {

score = 0.0;

description = \"All of the recipients have display names that are the same as their address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

CHECK_FROM {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

SUBJECT_ENDS_EXCLAIM {

score = 0.0;

description = \"Subject ends with an exclamation mark\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_IMS {

score = 3.0;

description = \"Forged X-Mailer: Internet Mail Service\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORGED_SENDER {

score = 0.300000;

description = \"Sender is forged (different From: header and smtp MAIL FROM: addresses)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCVD_COUNT_ONE {

score = 0.0;

description = \"Message has one Received header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

INVALID_RCPT_8BIT {

score = 6.0;

description = \"Invalid 8bit character in recipients headers\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORGED_MUA_THEBAT_BOUN {

score = 2.0;

description = \"Forged The Bat! MUA headers\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MAIL_RU_MAILER {

score = 0.0;

description = \"Sent with Mail.Ru webmail\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HEADER_CC_EMPTY_DELIMITER {

score = 1.0;

description = \"Cc header has no delimiter between header name and header value\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

OLD_X_MAILER {

score = 2.0;

description = \"X-Mailer header has a very old MUA version\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_GENERIC_RECEIVED4 {

score = 3.600000;

description = \"Forged generic Received header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FAKE_REPLY {

score = 1.0;

description = \"Fake reply\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

STRONGMAIL {

score = 6.0;

description = \"Sent via rogue \\\"strongmail\\\" MTA\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

EMAIL_PLUS_ALIASES {

score = 0.0;

description = \"Removes plus aliases from the email\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HAS_X_PRIO_FIVE {

score = 0.0;

description = \"Message has X-Priority header set to 5 or higher\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MISSING_MIME_VERSION {

score = 2.0;

description = \"MIME-Version header is missing in MIME message\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

CHECK_RCVD {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCVD_DOUBLE_IP_SPAM {

score = 2.0;

description = \"Has two Received headers containing bare IP addresses\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_REPLYTO {

score = 0.0;

description = \"Has Reply-To header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

REPLYTO_DN_EQ_FROM_DN {

score = 0.0;

description = \"Reply-To display name matches From\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MIME_MA_MISSING_HTML {

score = 1.0;

description = \"MIME multipart/alternative missing text/html part\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

REPLYTO_DOM_EQ_TO_DOM {

score = 0.0;

description = \"Reply-To domain matches the To domain\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

X_PHPOS_FAKE {

score = 3.0;

description = \"Fake X-PHP-Originating-Script header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

ENVFROM_VERP {

score = 0.0;

description = \"Envelope From is a VERP address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FROM_EQ_ENVFROM {

score = 0.0;

description = \"From address is the same as the envelope\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HAS_ORG_HEADER {

score = 0.0;

description = \"Has Organization header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MISSING_TO {

score = 2.0;

description = \"To header is missing\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

BROKEN_HEADERS {

score = 10.0;

description = \"Headers structure is likely broken\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FROM_DN_EQ_ADDR {

score = 1.0;

description = \"From header display name is the same as the address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FREEMAIL_REPLYTO_NEQ_FROM_DOM {

score = 3.0;

description = \"The From and Reply-To addresses in the email are from different freemail services\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RECEIVED_HELO_LOCALHOST {

score = 0.0;

description = \"Localhost HELO seen in Received header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

R_BAD_CTE_7BIT {

score = 3.500000;

description = \"Detects bad Content-Transfer-Encoding for text parts\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HEADER_FROM_EMPTY_DELIMITER {

score = 1.0;

description = \"From header has no delimiter between header name and header value\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUBJECT_HAS_QUESTION {

score = 0.0;

description = \"Subject contains a question mark\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_X_PRIO_ZERO {

score = 0.0;

description = \"Message has X-Priority header set to 0\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

TO_DN_SOME {

score = 0.0;

description = \"Some of the recipients have display names\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

ONCE_RECEIVED {

score = 0.100000;

description = \"One received header in a message\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

INFO_TO_INFO_LU {

score = 2.0;

description = \"info@ From/To address with List-Unsubscribe headers\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

REPLYTO_DOM_EQ_FROM_DOM {

score = 0.0;

description = \"Reply-To domain matches the From domain\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MIME_MA_MISSING_TEXT {

score = 2.0;

description = \"MIME multipart/alternative missing text/plain part\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCPT_COUNT_TWO {

score = 0.0;

description = \"Two recipients\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCPT_COUNT_THREE {

score = 0.0;

description = \"3-5 recipients\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HAS_X_PRIO {

score = 0.0;

description = \"X-Priority check callback rule\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

TO_DN_NONE {

score = 0.0;

description = \"None of the recipients have display names\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCVD_COUNT_TWO {

score = 0.0;

description = \"Message has two Received headers\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

CTE_CASE {

score = 0.500000;

description = \"\[78\]Bit .vs. \[78\]bit\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

SUBJECT_HAS_EXCLAIM {

score = 0.0;

description = \"Subject contains an exclamation mark\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MISSING_XM_UA {

score = 0.0;

description = \"Message has neither X-Mailer nor User-Agent header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

X_PHP_FORGED_0X {

score = 4.0;

description = \"X-PHP-Originating-Script header appears forged\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

APPLE_IOS_MAILER {

score = 0.0;

description = \"Sent with Apple iPhone/iPad Mail\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

R_MIXED_CHARSET {

score = 5.0;

description = \"Mixed characters in a message\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

ENVFROM_INVALID {

score = 2.0;

description = \"Envelope from does not have a valid format\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORGED_GENERIC_RECEIVED3 {

score = 3.600000;

description = \"Forged generic Received header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_LIST_UNSUB {

score = -0.010000;

description = \"Has List-Unsubscribe header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

INVALID_MSGID {

score = 1.700000;

description = \"Message-ID header is incorrect\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

REPLYTO_DOM_NEQ_FROM_DOM {

score = 0.0;

description = \"Reply-To domain does not match the From domain\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

SUBJECT_ENDS_SPACES {

score = 0.500000;

description = \"Subject ends with space characters\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

RCVD_COUNT_TWELVE {

score = 0.0;

description = \"Message has 12 or more Received headers\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FROM_NEQ_DISPLAY_NAME {

score = 4.0;

description = \"Display name contains an email address different to the From address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

BROKEN_CONTENT_TYPE {

score = 1.500000;

description = \"Message has part with broken content type\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MISSING_DATE {

score = 1.0;

description = \"Date header is missing\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORGED_MSGID_YAHOO {

score = 2.0;

description = \"Forged Yahoo Message-ID header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

TO_DN_EQ_ADDR_SOME {

score = 0.0;

description = \"Some of the recipients have display names that are the same as their address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

R_RCVD_SPAMBOTS {

score = 3.0;

description = \"Spambots signatures in received headers\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

R_MISSING_CHARSET {

score = 0.500000;

description = \"Charset header is missing\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MISSING_MID {

score = 2.500000;

description = \"Message-ID header is missing\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HEADER_FORGED_MDN {

score = 2.0;

description = \"Read confirmation address is different to return path\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

SPOOF_REPLYTO {

score = 6.0;

description = \"Reply-To is being used to spoof and trick the recipient to send an off-domain reply\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HEADER_DATE_EMPTY_DELIMITER {

score = 1.0;

description = \"Date header has no delimiter between header name and header value\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

TO_MATCH_ENVRCPT_SOME {

score = 0.0;

description = \"Some of the recipients match the envelope\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORGED_RECIPIENTS_MAILLIST {

score = 0.0;

description = \"Recipients are not the same as RCPT TO: mail command, but a message from a maillist\";

disabled = false;

one_shot = true;

extra_groups \[

\"composite\",

\]

}

MISSING_FROM {

score = 2.0;

description = \"Missing From header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCPT_COUNT_SEVEN {

score = 0.0;

description = \"7-11 recipients\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

REPLYTO_UNPARSEABLE {

score = 1.0;

description = \"Reply-To header could not be parsed\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HAS_X_PRIO_ONE {

score = 0.0;

description = \"Message has X-Priority header set to 1\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCPT_COUNT_GT_50 {

score = 0.0;

description = \"50+ recipients\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCVD_TLS_LAST {

score = 0.0;

description = \"Last hop used encrypted transports\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FROM_NAME_HAS_TITLE {

score = 1.0;

description = \"From header display name has a title (Mr/Mrs/Dr)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

PREVIOUSLY_DELIVERED {

score = 0.0;

description = \"Message either to a list or was forwarded\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCVD_HELO_USER {

score = 3.0;

description = \"HELO User spam pattern\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORGED_X_MAILER {

score = 4.500000;

description = \"Forged X-Mailer header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

R_HTTP_URL_IN_FROM {

score = 5.0;

description = \"HTTP URL preceded by the start of a line, quote, or whitespace, with normal or URL-encoded colons in From header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

TO_DOM_EQ_FROM_DOM {

score = 0.0;

description = \"To domain is the same as the From domain\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCPT_COUNT_TWELVE {

score = 0.0;

description = \"12-50 recipients\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORGED_OUTLOOK_TAGS {

score = 2.100000;

description = \"Message pretends to be send from Outlook but has \'strange\' tags\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FROM_NO_DN {

score = 0.0;

description = \"From header does not have a display name\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

INVALID_DATE {

score = 1.500000;

description = \"Malformed Date header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

R_NO_SPACE_IN_FROM {

score = 1.0;

description = \"No space in From header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_OUTLOOK_HTML {

score = 5.0;

description = \"Forged Outlook HTML signature\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FROM_DISPLAY_CALLBACK {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

REPLYTO_ADDR_EQ_FROM {

score = 0.0;

description = \"Reply-To header is identical to SMTP From\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORGED_SENDER_MAILLIST {

score = 0.0;

description = \"Sender is not the same as MAIL FROM: envelope, but a message is from a maillist\";

disabled = false;

one_shot = true;

extra_groups \[

\"composite\",

\]

}

TO_WRAPPED_IN_SPACES {

score = 2.0;

description = \"To address is wrapped in spaces inside angle brackets (e.g. display-name \< local-part@domain \>)\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

DIRECT_TO_MX {

score = 0.0;

description = \"Message has been directly delivered from MUA to local MX\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCVD_COUNT_FIVE {

score = 0.0;

description = \"Message has 5-7 Received headers\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORGED_GENERIC_RECEIVED {

score = 3.600000;

description = \"Forged generic Received header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUBJECT_ENDS_QUESTION {

score = 1.0;

description = \"Subject ends with a question mark\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_CALLBACK {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORGED_RECIPIENTS {

score = 2.0;

description = \"Recipients are not the same as RCPT TO: mail command\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

TRACKER_ID {

score = 3.840000;

description = \"Spam string at the end of message to make statistics fault\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FROM_NEQ_ENVFROM {

score = 0.0;

description = \"From address is different to the envelope\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

CT_EXTRA_SEMI {

score = 1.0;

description = \"Content-Type header ends with a semi-colon\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MAILLIST {

score = -0.200000;

description = \"Message seems to be from maillist\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HAS_X_PRIO_TWO {

score = 0.0;

description = \"Message has X-Priority header set to 2\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCPT_COUNT_FIVE {

score = 0.0;

description = \"5-7 recipients\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MISSING_SUBJECT {

score = 2.0;

description = \"Subject header is missing\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

CD_MM_BODY {

score = 2.0;

description = \"Content-Description header reads \\\"Mail message body\\\", commonly seen in spam\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

YANDEX_RU_MAILER {

score = 0.0;

description = \"Sent with Yandex webmail\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

GOOGLE_FORWARDING_MID_MISSING {

score = 2.500000;

description = \"Message was missing Message-ID pre-forwarding\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

TO_NEEDS_ENCODING {

score = 1.0;

description = \"To header needs encoding\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FROM_NEEDS_ENCODING {

score = 1.0;

description = \"From header needs encoding\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUBJECT_NEEDS_ENCODING {

score = 1.0;

description = \"Subject needs encoding\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

REPLYTO_EQ_TO_ADDR {

score = 5.0;

description = \"Reply-To is the same as the To address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

REPLYTO_EMAIL_HAS_TITLE {

score = 2.0;

description = \"Reply-To header has title\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCPT_COUNT_ONE {

score = 0.0;

description = \"One recipient\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

TO_EQ_FROM {

score = 0.0;

description = \"To address matches the From address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

CHECK_MIME {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

SUSPICIOUS_RECIPS {

score = 1.500000;

description = \"Recipients seems to be autogenerated (works if recipients count is more than 5)\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FAKE_RECEIVED_mail_ru {

score = 4.0;

description = \"Fake HELO mail.ru in Received header from non-mail.ru sender address\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_XOIP {

score = 0.0;

description = \"Has X-Originating-IP header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

REPLYTO_DOM_NEQ_TO_DOM {

score = 0.0;

description = \"Reply-To domain does not match the To domain\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

EMPTY_SUBJECT {

score = 1.0;

description = \"Subject header is empty\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

STOX_REPLY_TYPE {

score = 1.0;

description = \"Reply-type in Content-Type header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_HEADER_CTYPE_ONLY {

score = 2.0;

description = \"Only Content-Type header without other MIME headers\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

BOUNCE {

score = -0.100000;

description = \"(Non) Delivery Status Notification\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

SORTED_RECIPS {

score = 3.500000;

description = \"Recipients list seems to be sorted\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

INVALID_POSTFIX_RECEIVED {

score = 3.0;

description = \"Invalid Postfix Received header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

ENVFROM_PRVS {

score = 0.0;

description = \"Envelope From is a PRVS address that matches the From address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

CHECK_RECEIVED {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

MISSING_MIMEOLE {

score = 2.0;

description = \"Mime-OLE is needed but absent (e.g. fake Outlook or fake Exchange)\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FROM_HAS_DN {

score = 0.0;

description = \"From header has a display name\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCVD_NO_TLS_LAST {

score = 0.100000;

description = \"Last hop did not use encrypted transports\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

INVALID_FROM_8BIT {

score = 6.0;

description = \"Invalid 8bit character in From header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RATWARE_MS_HASH {

score = 2.0;

description = \"Forged Exchange messages\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

ONCE_RECEIVED_STRICT {

score = 4.0;

description = \"One received header with \'bad\' patterns inside\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

XM_CASE {

score = 0.500000;

description = \"X-mailer .vs. X-Mailer\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

DATE_IN_PAST {

score = 1.0;

description = \"Message date is in the past\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MULTIPLE_UNIQUE_HEADERS {

score = 7.0;

description = \"Repeated unique headers\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_X_PRIO_THREE {

score = 0.0;

description = \"Message has X-Priority header set to 3 or 4\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

CHECK_REPLYTO {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

R_MIXED_CHARSET_URL {

score = 7.0;

description = \"Mixed characters in a URL inside message\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MV_CASE {

score = 0.500000;

description = \"Mime-Version .vs. MIME-Version\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

APPLE_MAILER {

score = 0.0;

description = \"Sent with Apple Mail\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

R_UNDISC_RCPT {

score = 3.0;

description = \"Recipients are absent or undisclosed\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

TO_DN_ALL {

score = 0.0;

description = \"All the recipients have display names\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

GOOGLE_FORWARDING_MID_BROKEN {

score = 1.700000;

description = \"Message had invalid Message-ID pre-forwarding\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FROM_INVALID {

score = 2.0;

description = \"From header does not have a valid format\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

DATE_IN_FUTURE {

score = 4.0;

description = \"Message date is in the future\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FROM_NAME_EXCESS_SPACE {

score = 1.0;

description = \"From header display name contains excess whitespace\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORGED_GENERIC_RECEIVED2 {

score = 3.600000;

description = \"Forged generic Received header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

RCVD_COUNT_THREE {

score = 0.0;

description = \"Message has 3-5 Received headers\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

REPLYTO_EQ_FROM {

score = 0.0;

description = \"Reply-To header is identical to From header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

TAGGED_FROM {

score = 0.0;

description = \"SMTP from has plus tags\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MULTIPLE_FROM {

score = 8.0;

description = \"Multiple addresses in From header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

TAGGED_RCPT {

score = 0.0;

description = \"SMTP recipients have plus tags\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HAS_CD_HEADER {

score = 0.0;

description = \"Has Content-Description header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

TO_MATCH_ENVRCPT_ALL {

score = 0.0;

description = \"All of the recipients match the envelope\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCVD_VIA_SMTP_AUTH {

score = 0.0;

description = \"Authenticated hand-off was seen in Received headers\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCVD_TLS_ALL {

score = 0.0;

description = \"All hops used encrypted transports\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MIME_HTML_ONLY {

score = 0.200000;

description = \"Message has only an HTML part\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_INTERSPIRE_SIG {

score = 1.0;

description = \"Has Interspire fingerprint\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

TO_DN_RECIPIENTS {

score = 2.0;

description = \"To header display name is \\\"Recipients\\\"\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

SUBJ_BOUNCE_WORDS {

score = 0.0;

description = \"Words/phrases typical for DSN\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUBJECT_HAS_CURRENCY {

score = 1.0;

description = \"Subject contains currency\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HEADER_REPLYTO_EMPTY_DELIMITER {

score = 1.0;

description = \"Reply-To header has no delimiter between header name and header value\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HEADER_TO_EMPTY_DELIMITER {

score = 1.0;

description = \"To header has no delimiter between header name and header value\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

phishlens {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

PHISHLENS_ML_URL {

score = 1.0;

description = \"PhishLens ML URL classifier\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

PHISHLENS_LOG_EVENT {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

PHISHLENS_ML_EMAIL {

score = 1.0;

description = \"PhishLens ML email classifier\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

PHISHLENS_TEST {

score = 0.0;

description = \"PhishLens test symbol\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

phishing {

public = false;

disabled = false;

one_shot = false;

max_score = 10.0;

min_score = null;

description = \"Phishing in emails\";

symbols {

PH_SURBL_MULTI {

score = 7.500000;

description = \"A domain in the message is listed in SURBL as phishing\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"surblorg\",

\"rbl\",

\]

}

HACKED_WP_PHISHING {

score = 4.500000;

description = \"Phish message sent by hacked Wordpress instance\";

disabled = false;

one_shot = true;

extra_groups \[

\"compromised_hosts\",

\]

}

URL_REDIRECTOR_NESTED {

score = 1.0;

description = \"URL redirector nested limit has been reached\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

REDIRECTOR_FALSE {

score = 0.0;

description = \"Phishing exclusion symbol for known redirectors\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

PHISHED_EXCLUDED {

score = 0.0;

description = \"Phished URL found in exclusions list\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

PHISHING {

score = 4.0;

description = \"Phished URL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

PHISHED_OPENPHISH {

score = 7.0;

description = \"Phished URL found in openphish.com\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

PHISHED_GENERIC_SERVICE {

score = 0.0;

description = \"Phished URL found in generic service\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

PHISHED_WHITELISTED {

score = 0.0;

description = \"Phishing exclusion symbol for known exceptions\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

PHISHED_PHISHTANK {

score = 7.0;

description = \"Phished URL found in phishtank.com\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

excessb64 {

public = false;

disabled = false;

one_shot = false;

max_score = 3.0;

min_score = null;

symbols {

FROM_EXCESS_BASE64 {

score = 1.500000;

description = \"From header is unnecessarily encoded in base64\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

REPLYTO_EXCESS_BASE64 {

score = 1.500000;

description = \"Reply-To header is unnecessarily encoded in base64\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

TO_EXCESS_BASE64 {

score = 1.500000;

description = \"To header is unnecessarily encoded in base64\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

CC_EXCESS_BASE64 {

score = 1.500000;

description = \"Cc header is unnecessarily encoded in base64\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUBJ_EXCESS_BASE64 {

score = 1.500000;

description = \"Subject header is unnecessarily encoded in base64\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

forwarding {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

FWD_MAILRU {

score = 0.0;

description = \"Message was forwarded by Mail.ru\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FORWARDED {

score = 0.0;

description = \"Message was forwarded\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FWD_GOOGLE {

score = 0.0;

description = \"Message was forwarded by Google\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FWD_SIEVE {

score = 0.0;

description = \"Message was forwarded using Sieve\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FWD_CPANEL {

score = 0.0;

description = \"Message was forwarded using cPanel\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FWD_YANDEX {

score = 0.0;

description = \"Message was forwarded by Yandex\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FWD_SRS {

score = 0.0;

description = \"Message was forwarded using Sender Rewriting Scheme (SRS)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

mime {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

MIME_BASE64_TEXT_BOGUS {

score = 1.0;

description = \"Has text part encoded in base64 that does not contain any 8bit characters\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

CTYPE_MIXED_BOGUS {

score = 1.0;

description = \"multipart/mixed without non-textual part\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

CTYPE_MISSING_DISPOSITION {

score = 4.0;

description = \"Binary content-type not specified as an attachment\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MIME_BASE64_TEXT {

score = 0.100000;

description = \"Has text part encoded in base64\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

url {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

HAS_IPFS_GATEWAY_URL {

score = 6.0;

description = \"Message contains InterPlanetary File System (IPFS) gateway URL, likely malicious\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_ONION_URI {

score = 0.0;

description = \"Contains .onion hidden service URI\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

OMOGRAPH_URL {

score = 5.0;

description = \"URL contains both latin and non-latin characters\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

URI_COUNT_ODD {

score = 1.0;

description = \"Odd number of URIs in multipart/alternative message\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HAS_GOOGLE_REDIR {

score = 1.0;

description = \"Has google.com/url or alike Google redirection URL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_FILE_URL {

score = 2.0;

description = \"Contains file:// URL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

ZERO_WIDTH_SPACE_URL {

score = 7.0;

description = \"Zero width space in URL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

R_SUSPICIOUS_URL {

score = 5.0;

description = \"A message has been identified to contain an obfuscated or suspicious URL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_GUC_PROXY_URI {

score = 1.0;

description = \"Has googleusercontent.com proxy URL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_GOOGLE_FIREBASE_URL {

score = 2.0;

description = \"Contains firebasestorage.googleapis.com URL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

rspamdbl {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

RSPAMD_URIBL {

score = 4.500000;

description = \"Rspamd uribl, bl.rspamd.com\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

RSPAMD_EMAILBL {

score = 2.500000;

description = \"Rspamd emailbl, bl.rspamd.com\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

}

}

blocked {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

RECEIVED_SPAMHAUS_BLOCKED_OPENRESOLVER {

score = 0.0;

description = \"You are querying Spamhaus from an open resolver, please see https://www.spamhaus.org/returnc/pub/\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"spamhaus\",

\]

}

SURBL_BLOCKED {

score = 0.0;

description = \"SURBL: query blocked by policy/overusage\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"surblorg\",

\"rbl\",

\]

}

RBL_SPAMHAUS_BLOCKED {

score = 0.0;

description = \"You are exceeding the query limit, please see https://www.spamhaus.org/returnc/vol/\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"spamhaus\",

\]

}

DBL_BLOCKED_OPENRESOLVER {

score = 0.0;

description = \"You are querying Spamhaus from an open resolver, please see https://www.spamhaus.org/returnc/pub/\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\"rbl\",

\]

}

RECEIVED_SPAMHAUS_BLOCKED {

score = 0.0;

description = \"You are exceeding the query limit, please see https://www.spamhaus.org/returnc/vol/\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"spamhaus\",

\]

}

DNSWL_BLOCKED {

score = 0.0;

description = \"https://www.dnswl.org: Resolver blocked due to excessive queries\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"dnswl\",

\]

}

DWL_DNSWL_BLOCKED {

score = 0.0;

description = \"https://www.dnswl.org: Resolver blocked due to excessive queries (DWL)\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"dnswl\",

\]

}

RBL_SPAMHAUS_BLOCKED_OPENRESOLVER {

score = 0.0;

description = \"You are querying Spamhaus from an open resolver, please see https://www.spamhaus.org/returnc/pub/\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"spamhaus\",

\]

}

URIBL_BLOCKED {

score = 0.0;

description = \"URIBL.com: query refused, likely due to policy/overusage\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"uribl\",

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_BLOCKED {

score = 0.0;

description = \"Excessive number of queries to SenderScore RPBL, more info: https://knowledge.validity.com/hc/en-us/articles/20961730681243\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"senderscore\",

\]

}

RBL_SENDERSCORE_BLOCKED {

score = 0.0;

description = \"Excessive number of queries to SenderScore RPBL, more info: https://knowledge.validity.com/hc/en-us/articles/20961730681243\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"senderscore\",

\]

}

DBL_BLOCKED {

score = 0.0;

description = \"You are exceeding the query limit, please see https://www.spamhaus.org/returnc/vol/\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"spamhaus\",

\"rbl\",

\]

}

}

}

blocklistde {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

RECEIVED_BLOCKLISTDE {

score = 3.0;

description = \"Received address is listed in Blocklist (https://www.blocklist.de/)\";

disabled = false;

one_shot = true;

extra_groups \[

\"rbl\",

\]

}

RBL_BLOCKLISTDE {

score = 4.0;

description = \"From address is listed in Blocklist (https://www.blocklist.de/)\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

}

}

mime_types {

public = false;

disabled = false;

one_shot = false;

max_score = 10.0;

min_score = null;

description = \"Mime attachments rules\";

symbols {

MIME_DOUBLE_BAD_EXTENSION {

score = 3.0;

description = \"Bad extension cloaking\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_TRACE {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

MIME_ARCHIVE_IN_ARCHIVE {

score = 5.0;

description = \"Archive within another archive\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_UNKNOWN {

score = 0.100000;

description = \"Missing or unknown content-type\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

ENCRYPTED_PGP {

score = -0.500000;

description = \"Message is encrypted with PGP\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_GOOD {

score = -0.100000;

description = \"Known content-type\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

BOGUS_ENCRYPTED_AND_TEXT {

score = 10.0;

description = \"Bogus mix of encrypted and text/html payloads\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MIME_BAD_EXTENSION {

score = 2.0;

description = \"Bad extension\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_EXE_IN_GEN_SPLIT_RAR {

score = 5.0;

description = \"EXE file in RAR archive with generic split extension (e.g. .001)\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_ENCRYPTED_ARCHIVE {

score = 2.0;

description = \"Encrypted archive in a message\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_BAD {

score = 1.0;

description = \"Known bad content-type\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SIGNED_SMIME {

score = -2.0;

description = \"Message is signed with S/MIME\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_TYPES_CALLBACK {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

MIME_BAD_UNICODE {

score = 2.0;

description = \"Filename with known obscured unicode characters\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SIGNED_PGP {

score = -2.0;

description = \"Message is signed with PGP\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_OBFUSCATED_ARCHIVE {

score = 2.0;

description = \"Archive has files with clear obfuscation signs\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

ENCRYPTED_SMIME {

score = -0.500000;

description = \"Message is encrypted with S/MIME\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_BAD_ATTACHMENT {

score = 4.0;

description = \"Invalid attachment mime type\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

antivirus {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {}

}

ebl {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

MSBL_EBL {

score = 7.500000;

description = \"MSBL emailbl (https://www.msbl.org/)\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

MSBL_EBL_GREY {

score = 0.500000;

description = \"MSBL emailbl grey list (https://www.msbl.org/)\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

}

}

hfilter {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

description = \"SMTP envelope filter\";

symbols {

HFILTER_URL_ONELINE {

score = 2.500000;

description = \"One line URL and text in body\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HELO_3 {

score = 2.0;

description = \"Helo host checks (medium)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HOSTNAME_1 {

score = 0.500000;

description = \"Hostname checks (very low)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HELO_4 {

score = 2.500000;

description = \"Helo host checks (hard)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HELO_BAREIP {

score = 3.0;

description = \"Helo host is bare ip\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HOSTNAME_4 {

score = 2.500000;

description = \"Hostname checks (hard)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HELO_1 {

score = 0.500000;

description = \"Helo host checks (very low)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HELO_5 {

score = 3.0;

description = \"Helo host checks (very hard)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HELO_NORESOLVE_MX {

score = 0.200000;

description = \"MX found in Helo and no resolve\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HOSTNAME_3 {

score = 2.0;

description = \"Hostname checks (medium)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_RCPT_BOUNCEMOREONE {

score = 1.500000;

description = \"Message from bounce and over 1 recipient\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_FROMHOST_NORES_A_OR_MX {

score = 1.500000;

description = \"FROM host no resolve to A or MX\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HELO_2 {

score = 1.0;

description = \"Helo host checks (low)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HELO_BADIP {

score = 4.500000;

description = \"Helo host is very bad ip\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HOSTNAME_2 {

score = 1.0;

description = \"Hostname checks (low)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HOSTNAME_5 {

score = 3.0;

description = \"Hostname checks (very hard)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_FROM_BOUNCE {

score = 0.0;

description = \"Bounce message\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RDNS_DNSFAIL {

score = 0.0;

description = \"PTR verification DNS error\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HELO_NOT_FQDN {

score = 2.0;

description = \"Helo not FQDN\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HELO_NORES_A_OR_MX {

score = 0.300000;

description = \"Helo no resolve to A or MX\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_FROMHOST_NORESOLVE_MX {

score = 0.500000;

description = \"MX found in FROM host and no resolve\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_FROMHOST_NOT_FQDN {

score = 3.0;

description = \"FROM host not FQDN\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HOSTNAME_UNKNOWN {

score = 2.500000;

description = \"Unknown client hostname (PTR or FCrDNS verification failed)\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

RDNS_NONE {

score = 2.0;

description = \"Cannot resolve reverse DNS for sender\'s IP\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_HELO_IP_A {

score = 1.0;

description = \"Helo A IP != hostname IP\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HFILTER_URL_ONLY {

score = 2.200000;

description = \"URL only in body\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

spamhaus {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

RBL_SPAMHAUS_DROP {

score = 7.0;

description = \"From address is listed in Spamhaus DROP\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SPAMHAUS_PBL {

score = 2.0;

description = \"From address is listed in Spamhaus PBL\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

DBL_BLOCKED {

score = 0.0;

description = \"You are exceeding the query limit, please see https://www.spamhaus.org/returnc/vol/\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"blocked\",

\"rbl\",

\]

}

RBL_SPAMHAUS_BLOCKED {

score = 0.0;

description = \"You are exceeding the query limit, please see https://www.spamhaus.org/returnc/vol/\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"blocked\",

\]

}

DBL_ABUSE_BOTNET {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit botnet C&C\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

RBL_SPAMHAUS_BLOCKED_OPENRESOLVER {

score = 0.0;

description = \"You are querying Spamhaus from an open resolver, please see https://www.spamhaus.org/returnc/pub/\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"blocked\",

\]

}

DBL_PROHIBIT {

score = 0.0;

description = \"DBL uribl IP queries prohibited!\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

DBL_ABUSE {

score = 5.0;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit spam\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

SPAMHAUS_ZEN_URIBL {

score = 0.0;

description = \"Unrecognised result from Spamhaus ZEN URIBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\]

}

RBL_SPAMHAUS {

score = 0.0;

description = \"Unrecognised result from Spamhaus ZEN\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RECEIVED_SPAMHAUS_BLOCKED {

score = 0.0;

description = \"You are exceeding the query limit, please see https://www.spamhaus.org/returnc/vol/\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"blocked\",

\]

}

DBL_BOTNET {

score = 7.500000;

description = \"A domain in the message is listed in Spamhaus DBL as botnet C&C\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

RECEIVED_SPAMHAUS_PBL {

score = 0.0;

description = \"Received address is listed in Spamhaus PBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"rbl\",

\]

}

URIBL_SBL {

score = 6.500000;

description = \"A domain in the message body resolves to an IP listed in Spamhaus SBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\]

}

RBL_SPAMHAUS_SBL {

score = 4.0;

description = \"From address is listed in Spamhaus SBL\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

DBL_BLOCKED_OPENRESOLVER {

score = 0.0;

description = \"You are querying Spamhaus from an open resolver, please see https://www.spamhaus.org/returnc/pub/\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"blocked\",

\"rbl\",

\]

}

RECEIVED_SPAMHAUS_SBL {

score = 3.0;

description = \"Received address is listed in Spamhaus SBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"rbl\",

\]

}

DBL_ABUSE_REDIR {

score = 5.0;

description = \"A domain in the message is listed in Spamhaus DBL as spammed redirector domain\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

RBL_SPAMHAUS_CSS {

score = 2.0;

description = \"From address is listed in Spamhaus CSS\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

DBL_ABUSE_PHISH {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit phish\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

RECEIVED_SPAMHAUS_XBL {

score = 1.0;

description = \"Received address is listed in Spamhaus XBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"rbl\",

\]

}

DBL_SPAM {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as spam\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

URIBL_PBL {

score = 0.010000;

description = \"A domain in the message body resolves to an IP listed in Spamhaus PBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\]

}

URIBL_DROP {

score = 5.0;

description = \"A domain in the message body resolves to an IP listed in Spamhaus DROP\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\]

}

RECEIVED_SPAMHAUS_CSS {

score = 1.0;

description = \"Received address is listed in Spamhaus CSS\";

disabled = false;

one_shot = true;

extra_groups \[

\"rbl\",

\]

}

DBL_PHISH {

score = 7.500000;

description = \"A domain in the message is listed in Spamhaus DBL as phishing\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

DBL_ABUSE_MALWARE {

score = 6.500000;

description = \"A domain in the message is listed in Spamhaus DBL as abused legit malware\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

RBL_SPAMHAUS_XBL {

score = 4.0;

description = \"From address is listed in Spamhaus XBL\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

DBL {

score = 0.0;

description = \"Unrecognised result from Spamhaus DBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

DBL_MALWARE {

score = 7.500000;

description = \"A domain in the message is listed in Spamhaus DBL as malware\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

RECEIVED_SPAMHAUS_BLOCKED_OPENRESOLVER {

score = 0.0;

description = \"You are querying Spamhaus from an open resolver, please see https://www.spamhaus.org/returnc/pub/\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"blocked\",

\]

}

URIBL_XBL {

score = 3.0;

description = \"A domain in the message body resolves to an IP listed in Spamhaus XBL\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\]

}

URIBL_SBL_CSS {

score = 5.0;

description = \"A domain in the message body resolves to an IP listed in Spamhaus CSS\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\]

}

RECEIVED_SPAMHAUS_DROP {

score = 6.0;

description = \"Received address is listed in Spamhaus DROP\";

disabled = false;

one_shot = true;

extra_groups \[

\"rbl\",

\]

}

}

}

spf {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

R_SPF_FAIL {

score = 1.0;

description = \"SPF verification failed\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

SPF_CHECK {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

WHITELIST_SPF_DKIM {

score = -3.0;

description = \"Mail comes from the whitelisted domain and has valid SPF and DKIM policies\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\"dkim\",

\]

}

BLACKLIST_DMARC {

score = 6.0;

description = \"Mail comes from the whitelisted domain and has failed DMARC and DKIM policies\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\"dmarc\",

\"dkim\",

\]

}

BLACKLIST_SPF_DKIM {

score = 3.0;

description = \"Mail comes from the whitelisted domain and has no valid SPF policy or a bad DKIM signature\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\"dkim\",

\]

}

R_SPF_PERMFAIL {

score = 0.0;

description = \"SPF record is malformed or persistent DNS error\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

R_SPF_ALLOW {

score = -0.200000;

description = \"SPF verification allows sending\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

R_SPF_SOFTFAIL {

score = 0.0;

description = \"SPF verification soft-failed\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

R_SPF_NEUTRAL {

score = 0.0;

description = \"SPF policy is neutral\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

R_SPF_PLUSALL {

score = 4.0;

description = \"SPF record allows to send from any IP\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

WHITELIST_DMARC {

score = -7.0;

description = \"Mail comes from the whitelisted domain and has valid DMARC and DKIM policies\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\"dmarc\",

\"dkim\",

\]

}

R_SPF_DNSFAIL {

score = 0.0;

description = \"SPF DNS failure\";

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\]

}

R_SPF_NA {

score = 0.0;

description = \"Missing SPF record\";

disabled = false;

one_shot = true;

extra_groups \[

\"policies\",

\]

}

BLACKLIST_SPF {

score = 1.0;

description = \"Mail comes from the whitelisted domain and has no valid SPF policy\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\]

}

WHITELIST_SPF {

score = -1.0;

description = \"Mail comes from the whitelisted domain and has a valid SPF policy\";

disabled = false;

one_shot = false;

extra_groups \[

\"whitelist\",

\]

}

}

}

surblorg {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

CRACKED_SURBL {

score = 5.0;

description = \"A domain in the message is listed in SURBL as cracked\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

SURBL_BLOCKED {

score = 0.0;

description = \"SURBL: query blocked by policy/overusage\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"blocked\",

\"rbl\",

\]

}

PH_SURBL_MULTI {

score = 7.500000;

description = \"A domain in the message is listed in SURBL as phishing\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"phishing\",

\"rbl\",

\]

}

ABUSE_SURBL {

score = 5.0;

description = \"A domain in the message is listed in SURBL as abused\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

CT_SURBL {

score = 0.0;

description = \"A domain in the message is listed in SURBL as a clicktracker\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

MW_SURBL_MULTI {

score = 7.500000;

description = \"A domain in the message is listed in SURBL as malware\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

DM_SURBL {

score = 0.0;

description = \"A domain in the message is listed in SURBL as belonging to a disposable email service\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

}

}

uribl {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

URIBL_GREY {

score = 2.500000;

description = \"A domain in the message is listed in URIBL.com grey\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

URIBL_MULTI {

score = 0.0;

description = \"Unrecognised result from URIBL.com\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

URIBL_BLOCKED {

score = 0.0;

description = \"URIBL.com: query refused, likely due to policy/overusage\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"blocked\",

\"rbl\",

\]

}

URIBL_BLACK {

score = 7.500000;

description = \"A domain in the message is listed in URIBL.com black\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

URIBL_RED {

score = 0.500000;

description = \"A domain in the message is listed in URIBL.com red\";

disabled = false;

one_shot = true;

extra_groups \[

\"surbl\",

\"rbl\",

\]

}

}

}

external_services {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {}

}

composite {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

SUSPICIOUS_AUTH_ORIGIN {

score = 0.0;

description = \"Message authenticated, but from a suspicios origin (potentially an injector)\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_RECIPIENTS_FORWARDING {

score = 0.0;

description = \"FORGED_RECIPIENTS & g:forwarding\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

UNDISC_RCPTS_BULK {

score = 3.0;

description = \"Missing or undisclosed recipients with a bulk signature\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUSPICIOUS_URL_IN_SUSPICIOUS_MESSAGE {

score = 1.0;

description = \"Message contains redirector, anonymous or IPFS gateway URL and is marked by fuzzy/bayes/SURBL/RBL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

RCVD_UNAUTH_PBL {

score = 2.0;

description = \"Relayed through Spamhaus PBL IP without sufficient authentication (possibly indicating an open relay)\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

APPLE_MAILER_COMMON {

score = 0.0;

description = \"Message was sent by \'Apple Mail\' and has common symbols in place\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_SENDER_MAILLIST {

score = 0.0;

description = \"Sender is not the same as MAIL FROM: envelope, but a message is from a maillist\";

disabled = false;

one_shot = true;

extra_groups \[

\"headers\",

\]

}

PHISH_EMOTION {

score = 1.0;

description = \"Phish message with subject trying to address users emotion\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

DMARC_POLICY_ALLOW_WITH_FAILURES {

score = -0.500000;

description = \"DMARC permit policy with DKIM/SPF failure\";

disabled = false;

one_shot = true;

extra_groups \[

\"policies\",

\"dmarc\",

\]

}

AUTH_NA_OR_FAIL {

score = 1.0;

description = \"No authenticating method SPF/DKIM/DMARC/ARC was successful\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

REDIRECTOR_URL_ONLY {

score = 1.0;

description = \"Message only contains a redirector URL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_RECIPIENTS_MAILLIST {

score = 0.0;

description = \"Recipients are not the same as RCPT TO: mail command, but a message from a maillist\";

disabled = false;

one_shot = true;

extra_groups \[

\"headers\",

\]

}

FORGED_SENDER_VERP_SRS {

score = 0.0;

description = \"FORGED_SENDER & (ENVFROM_PRVS \| ENVFROM_VERP)\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_ANON_DOMAIN {

score = 0.100000;

description = \"Contains one or more domains trying to disguise owner/destination\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

BROKEN_HEADERS_MAILLIST {

score = 0.0;

description = \"Negate BROKEN_HEADERS when message comes via some mailing list\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

AUTOGEN_PHP_SPAMMY {

score = 1.0;

description = \"Message was generated by PHP script and contains some spam indicators\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

APPLE_IOS_MAILER_COMMON {

score = 0.0;

description = \"Message was sent by \'Apple iOS Mail\' and has common symbols in place\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

IP_SCORE_FREEMAIL {

score = 0.0;

description = \"Negate IP_SCORE when message comes from FreeMail\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

VIOLATED_DIRECT_SPF {

score = 3.500000;

description = \"Has no Received (or no trusted received relays) and SPF policy fails or soft fails\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

AUTH_NA {

score = 1.0;

description = \"Authenticating message via SPF/DKIM/DMARC/ARC not available\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FREEMAIL_REPLYTO_NEQ_FROM {

score = 2.0;

description = \"Reply-To is a Freemail address and it not match From header or SMTP From, also From is not another Freemail\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_BAD_EXT_IN_OBFUSCATED_ARCHIVE {

score = 8.0;

description = \"Attachment with bad extension and archive that has filename with clear obfuscation signs\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

BAD_REP_POLICIES {

score = 0.100000;

description = \"Contains valid policies but are also marked by fuzzy/bayes/SURBL/RBL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MISSING_MID_ALLOWED {

score = 0.0;

description = \"MISSING_MID_ALLOWED\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_MAILLIST {

score = 0.0;

description = \"Avoid false positives for FORGED_MUA\_\* in maillist\";

disabled = false;

one_shot = true;

extra_groups \[

\"mua\",

\]

}

SPF_FAIL_FORWARDING {

score = 0.0;

description = \"g:forwarding & (R_SPF_SOFTFAIL \| R_SPF_FAIL)\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

INVALID_MSGID_ALLOWED {

score = 0.0;

description = \"INVALID_MSGID_ALLOWED\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

RCVD_DKIM_ARC_DNSWL_HI {

score = -1.0;

description = \"Sufficiently DKIM/ARC signed and received from IP with high trust at DNSWL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_SENDER_FORWARDING {

score = 0.0;

description = \"Forged sender, but message is forwarded\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MIME_BAD_EXT_WITH_BAD_UNICODE {

score = 8.0;

description = \"Attachment with bad extension and filename that has known obscured unicode characters\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

RCVD_DKIM_ARC_DNSWL_MED {

score = -0.500000;

description = \"Sufficiently DKIM/ARC signed and received from IP with medium trust at DNSWL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

DKIM_MIXED {

score = 0.0;

description = \"-R_DKIM_ALLOW & (R_DKIM_TEMPFAIL \| R_DKIM_PERMFAIL \| R_DKIM_REJECT)\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

BOUNCE_NO_AUTH {

score = 1.0;

description = \"(AUTH_NA \| AUTH_NA_OR_FAIL) & (BOUNCE \| SUBJ_BOUNCE_WORDS)\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

mid {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

MID_END_EQ_FROM_USER_PART {

score = 4.0;

description = \"Message-ID RHS (after @) and MIME from local part are the same\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

CHECK_MID {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

KNOWN_MID {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

KNOWN_NO_MID {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

KNOWN_MID_CALLBACK {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

fuzzy {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

description = \"Fuzzy hashes group\";

symbols {

FUZZY_DENIED {

score = 12.0;

description = \"Denied fuzzy hash, bl.rspamd.com\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FUZZY_PROB {

score = 5.0;

description = \"Probable fuzzy hash, bl.rspamd.com\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FUZZY_ENCRYPTION_REQUIRED {

score = 0.0;

description = \"Fuzzy encryption is required by a server\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FUZZY_WHITE {

score = -2.100000;

description = \"Whitelisted fuzzy hash, bl.rspamd.com\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FUZZY_FORBIDDEN {

score = 0.0;

description = \"Fuzzy access denied\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FUZZY_RATELIMITED {

score = 0.0;

description = \"Fuzzy rate limit is reached\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FUZZY_UNKNOWN {

score = 5.0;

description = \"Generic fuzzy hash match, bl.rspamd.com\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FUZZY_CALLBACK {

score = 0.0;

description = \"Fuzzy check callback\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

senderscore {

public = false;

disabled = false;

one_shot = false;

max_score = 4.0;

min_score = null;

symbols {

RBL_SENDERSCORE_NA {

score = 0.0;

description = \"From address is listed in SenderScore RPBL - noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_2 {

score = 3.0;

description = \"SenderScore Reputation: Bad (20-29).\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_SUS_ATT_NA {

score = 1.0;

description = \"From address is listed in SenderScore RPBL - suspect_attachments+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_SCORE {

score = 2.0;

description = \"From address is listed in SenderScore RPBL - sender_score\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_9 {

score = -1.0;

description = \"SenderScore Reputation: Good (90-100).\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_4 {

score = 2.0;

description = \"SenderScore Reputation: Bad (40-49).\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_1 {

score = 3.500000;

description = \"SenderScore Reputation: Bad (10-19).\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_UNKNOWN {

score = 0.0;

description = \"Unrecognized result from SenderScore Reputation list.\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_SCORE_NA {

score = 2.0;

description = \"From address is listed in SenderScore RPBL - sender_score+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_BLOCKED {

score = 0.0;

description = \"Excessive number of queries to SenderScore RPBL, more info: https://knowledge.validity.com/hc/en-us/articles/20961730681243\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"blocked\",

\]

}

RBL_SENDERSCORE_REPUT_8 {

score = 0.0;

description = \"SenderScore Reputation: Neutral (80-89).\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_SCORE_PRST_NA {

score = 4.0;

description = \"From address is listed in SenderScore RPBL - sender_score+pristine+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_PRST_NA {

score = 2.0;

description = \"From address is listed in SenderScore RPBL - pristine+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_PRST_NA_BOT {

score = 3.0;

description = \"From address is listed in SenderScore RPBL - pristine+noauth+botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_PRST_BOT {

score = 3.0;

description = \"From address is listed in SenderScore RPBL - pristine+botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_SCORE_SUS_ATT_NA {

score = 3.0;

description = \"From address is listed in SenderScore RPBL - sender_score+suspect_attachments+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_6 {

score = 1.0;

description = \"SenderScore Reputation: Bad (60-69).\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_PRST {

score = 2.0;

description = \"From address is listed in SenderScore RPBL - pristine\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_0 {

score = 4.0;

description = \"SenderScore Reputation: Very Bad (0-9).\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_SUS_ATT {

score = 1.0;

description = \"From address is listed in SenderScore RPBL - suspect_attachments\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_SCORE_PRST {

score = 4.0;

description = \"From address is listed in SenderScore RPBL - sender_score+pristine\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_3 {

score = 2.500000;

description = \"SenderScore Reputation: Bad (30-39).\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_5 {

score = 1.500000;

description = \"SenderScore Reputation: Bad (50-59).\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_SUS_ATT_PRST_NA {

score = 3.0;

description = \"From address is listed in SenderScore RPBL - suspect_attachments+pristine+noauth\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_NA_BOT {

score = 1.0;

description = \"From address is listed in SenderScore RPBL - noauth+botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_7 {

score = 0.500000;

description = \"SenderScore Reputation: Bad (70-79).\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_SUS_ATT_NA_BOT {

score = 1.500000;

description = \"From address is listed in SenderScore RPBL - suspect_attachments+noauth+botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_SUS_ATT_PRST_NA_BOT {

score = 3.500000;

description = \"From address is listed in SenderScore RPBL - suspect_attachments+pristine+noauth+botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_BOT {

score = 2.0;

description = \"From address is listed in SenderScore RPBL - botnet\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_SENDERSCORE_REPUT_BLOCKED {

score = 0.0;

description = \"Excessive number of queries to SenderScore RPBL, more info: https://knowledge.validity.com/hc/en-us/articles/20961730681243\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\"blocked\",

\]

}

}

}

malware {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

EXE_ARCHIVE_CLICKBAIT_FILENAME {

score = 9.0;

description = \"exe file in archive with clickbait filename\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

EXE_ARCHIVE_CLICKBAIT_SUBJECT {

score = 9.0;

description = \"exe file in archive with clickbait subject\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MISIDENTIFIED_RAR {

score = 4.0;

description = \"rar with wrong extension\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

EXE_IN_ARCHIVE {

score = 1.500000;

description = \"exe file in archive\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

EXE_IN_MISIDENTIFIED_RAR {

score = 5.0;

description = \"rar with wrong extension containing exe file\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SINGLE_FILE_ARCHIVE_WITH_EXE {

score = 5.0;

description = \"single file container bearing executable\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

mailspike {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

MAILSPIKE {

score = 0.0;

description = \"Unrecognised result from Mailspike\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_MAILSPIKE_BAD {

score = 1.0;

description = \"From address is listed in Mailspike RBL - bad reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_MAILSPIKE_VERYBAD {

score = 1.500000;

description = \"From address is listed in Mailspike RBL - very bad reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RWL_MAILSPIKE_GOOD {

score = -0.100000;

description = \"From address is listed in Mailspike RWL - good reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RWL_MAILSPIKE_VERYGOOD {

score = -0.200000;

description = \"From address is listed in Mailspike RWL - very good reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RWL_MAILSPIKE_POSSIBLE {

score = 0.0;

description = \"From address is listed in Mailspike RWL - possibly legit\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RWL_MAILSPIKE_EXCELLENT {

score = -0.400000;

description = \"From address is listed in Mailspike RWL - excellent reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RWL_MAILSPIKE_NEUTRAL {

score = 0.0;

description = \"Neutral result from Mailspike\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

RBL_MAILSPIKE_WORST {

score = 2.0;

description = \"From address is listed in Mailspike RBL - worst possible reputation\";

disabled = false;

one_shot = false;

extra_groups \[

\"rbl\",

\]

}

}

}

ungrouped {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

RBL_SEM_IPV6_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

ASN {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

DKIM_SIGNED {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\"dkim\",

\]

}

ML_EMAIL_SCORE {

score = 1.0;

description = \"PhishLens ML email score\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

ML_URL_SCORE {

score = 1.0;

description = \"PhishLens ML URL score\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MSBL_EBL_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

BLOCKLISTDE_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

GREYLIST {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

SPAMHAUS_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

SEM_URIBL_FRESH15_UNKNOWN_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

DWL_DNSWL_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

SPF_CHECK {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\"spf\",

\]

}

ML_DEBUG_TEST {

score = 0.0;

description = \"Debug ML lua\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

SURBL_HASHBL_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

SINGLE_SHORT_PART {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

SURBL_MULTI_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

URIBL_MULTI_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RBL_SEM_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

UDF_COMPRESSION_500PLUS {

score = 9.0;

description = \"very well compressed img file in archive\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

ASN_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RBL_VIRUSFREE_UNKNOWN_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

MAILSPIKE_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RCVD_IN_DNSWL_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RBL_SENDERSCORE_REPUT_UNKNOWN_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RSPAMD_EMAILBL_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

DBL_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

RSPAMD_URIBL_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

ARC_SIGNED {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[

\"policies\",

\"arc\",

\]

}

SEM_URIBL_UNKNOWN_FAIL {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

html {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

ZERO_FONT {

score = 1.0;

description = \"Zero sized font used\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HTML_SHORT_LINK_IMG_1 {

score = 2.0;

description = \"Short HTML part (0..1K) with a link to an image\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

R_WHITE_ON_WHITE {

score = 4.0;

description = \"Message contains low contrast text\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HTML_SHORT_LINK_IMG_2 {

score = 1.0;

description = \"Short HTML part (1K..1.5K) with a link to an image\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HTML_VISIBLE_CHECKS {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

HTML_SHORT_LINK_IMG_3 {

score = 0.500000;

description = \"Short HTML part (1.5K..2K) with a link to an image\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HAS_DATA_URI {

score = 0.0;

description = \"Has Data URI encoding\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HTTP_TO_IP {

score = 1.0;

description = \"HTML anchor points to an IP address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

R_EMPTY_IMAGE {

score = 2.0;

description = \"Message contains empty parts and image\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MANY_INVISIBLE_PARTS {

score = 1.0;

description = \"Many parts are visually hidden\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

R_SUSPICIOUS_IMAGES {

score = 5.0;

description = \"Message has high image to text ratio\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HTTP_TO_HTTPS {

score = 0.500000;

description = \"The anchor text contains a distinct scheme compared to the target URL\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

EXT_CSS {

score = 1.0;

description = \"Message contains external CSS reference\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

DATA_URI_OBFU {

score = 2.0;

description = \"Uses Data URI encoding to obfuscate plain or HTML in base64\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HTML_META_REFRESH_URL {

score = 5.0;

description = \"Has HTML Meta refresh URL\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

subject {

public = false;

disabled = false;

one_shot = false;

max_score = 6.0;

min_score = null;

description = \"Subject filters\";

symbols {

SUBJ_ALL_CAPS {

score = 3.0;

description = \"Subject contains mostly capital letters\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

LONG_SUBJ {

score = 3.0;

description = \"Subject is very long\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

URL_IN_SUBJECT {

score = 4.0;

description = \"Subject contains URL\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

replies {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

REPLIES_SET {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

REPLIES_CHECK {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

REPLY {

score = -4.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

mua {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

description = \"MUA forgeries\";

symbols {

FORGED_MUA_THEBAT_MSGID_UNKNOWN {

score = 3.0;

description = \"Message pretends to be send from The Bat! but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_KMAIL_MSGID_UNKNOWN {

score = 2.500000;

description = \"Message pretends to be send from KMail but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_OPERA_MSGID {

score = 4.0;

description = \"Message pretends to be send from Opera Mail but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_SEAMONKEY_MSGID {

score = 4.0;

description = \"Forged mail pretending to be from Mozilla Seamonkey but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_SEAMONKEY_MSGID_UNKNOWN {

score = 2.500000;

description = \"Forged mail pretending to be from Mozilla Seamonkey but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_OUTLOOK {

score = 3.0;

description = \"Forged Outlook MUA\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUSPICIOUS_BOUNDARY2 {

score = 4.0;

description = \"Suspicious boundary in Content-Type header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_THEBAT_MSGID {

score = 4.0;

description = \"Message pretends to be send from The Bat! but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUSPICIOUS_BOUNDARY3 {

score = 3.0;

description = \"Suspicious boundary in Content-Type header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUSPICIOUS_BOUNDARY4 {

score = 4.0;

description = \"Suspicious boundary in Content-Type header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUSPICIOUS_BOUNDARY {

score = 5.0;

description = \"Suspicious boundary in Content-Type header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_POSTBOX_MSGID_UNKNOWN {

score = 2.500000;

description = \"Forged mail pretending to be from Postbox but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_MOZILLA_MAIL_MSGID {

score = 4.0;

description = \"Message pretends to be send from Mozilla Mail but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_THUNDERBIRD_MSGID_UNKNOWN {

score = 2.500000;

description = \"Forged mail pretending to be from Mozilla Thunderbird but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_MAILLIST {

score = 0.0;

description = \"Avoid false positives for FORGED_MUA\_\* in maillist\";

disabled = false;

one_shot = true;

extra_groups \[

\"composite\",

\]

}

FORGED_MUA_THUNDERBIRD_MSGID {

score = 4.0;

description = \"Forged mail pretending to be from Mozilla Thunderbird but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_MOZILLA_MAIL_MSGID_UNKNOWN {

score = 2.500000;

description = \"Message pretends to be send from Mozilla Mail but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FORGED_MUA_POSTBOX_MSGID {

score = 4.0;

description = \"Forged mail pretending to be from Postbox but has forged Message-ID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

whitelist {

public = false;

disabled = false;

one_shot = false;

max_score = 10.0;

min_score = null;

description = \"White lists group\";

symbols {

WHITELIST_DKIM {

score = -1.0;

description = \"Mail comes from the whitelisted domain and has a valid DKIM signature\";

disabled = false;

one_shot = false;

extra_groups \[

\"dkim\",

\]

}

WHITELIST_SPF_DKIM {

score = -3.0;

description = \"Mail comes from the whitelisted domain and has valid SPF and DKIM policies\";

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\"dkim\",

\]

}

BLACKLIST_DMARC {

score = 6.0;

description = \"Mail comes from the whitelisted domain and has failed DMARC and DKIM policies\";

disabled = false;

one_shot = false;

extra_groups \[

\"dmarc\",

\"spf\",

\"dkim\",

\]

}

WHITELIST_DMARC {

score = -7.0;

description = \"Mail comes from the whitelisted domain and has valid DMARC and DKIM policies\";

disabled = false;

one_shot = false;

extra_groups \[

\"dmarc\",

\"spf\",

\"dkim\",

\]

}

BLACKLIST_SPF_DKIM {

score = 3.0;

description = \"Mail comes from the whitelisted domain and has no valid SPF policy or a bad DKIM signature\";

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\"dkim\",

\]

}

BLACKLIST_DKIM {

score = 2.0;

description = \"Mail comes from the whitelisted domain and has non-valid DKIM signature\";

disabled = false;

one_shot = false;

extra_groups \[

\"dkim\",

\]

}

WHITELIST_SPF {

score = -1.0;

description = \"Mail comes from the whitelisted domain and has a valid SPF policy\";

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\]

}

BLACKLIST_SPF {

score = 1.0;

description = \"Mail comes from the whitelisted domain and has no valid SPF policy\";

disabled = false;

one_shot = false;

extra_groups \[

\"spf\",

\]

}

}

}

blankspam {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

COMPLETELY_EMPTY {

score = 15.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

SHORT_PART_BAD_HEADERS {

score = 7.0;

description = \"MISSING_ESSENTIAL_HEADERS & SINGLE_SHORT_PART\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MISSING_ESSENTIAL_HEADERS {

score = 7.0;

description = \"Common headers were entirely absent\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

content {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

description = \"Content rules\";

symbols {

PDF_TIMEOUT {

score = 0.0;

description = \"There is a PDF in the message that caused timeout in processing\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

PDF_LONG_TRAILER {

score = 0.200000;

description = \"There is an PDF with a long trailer in the message\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

PDF_JAVASCRIPT {

score = 0.100000;

description = \"There is an PDF with JavaScript in the message\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

PDF_MANY_OBJECTS {

score = 0.0;

description = \"There is a PDF with too many objects in the message\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

PDF_ENCRYPTED {

score = 0.300000;

description = \"There is an encrypted PDF in the message\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

PDF_SUSPICIOUS {

score = 4.500000;

description = \"There is an PDF with suspicious properties in the message\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

\"Message ID\" {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

MID_CONTAINS_TO {

score = 1.0;

description = \"Message-ID contains To address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MID_MISSING_BRACKETS {

score = 0.500000;

description = \"Message-ID is missing \<\>\'s\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MID_RHS_MATCH_TO {

score = 1.0;

description = \"Message-ID RHS matches To domain\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MID_RHS_NOT_FQDN {

score = 0.500000;

description = \"Message-ID RHS is not a fully-qualified domain name\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MID_RHS_MATCH_FROM {

score = 0.0;

description = \"Message-ID RHS matches From domain\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MID_CONTAINS_FROM {

score = 1.0;

description = \"Message-ID contains From address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MID_BARE_IP {

score = 2.0;

description = \"Message-ID RHS is a bare IP address\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MID_RHS_IP_LITERAL {

score = 0.500000;

description = \"Message-ID RHS is an IP-literal\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

MID_RHS_MATCH_FROMTLD {

score = 0.0;

description = \"Message-ID RHS matches From domain tld\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

headers,mime {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

CHECK_TO_CC {

score = 0.0;

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}

compromised_hosts {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

URI_HIDDEN_PATH {

score = 1.0;

description = \"Message contains URI with a hidden path\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

XAW_SERVICE_ACCT {

score = 1.0;

description = \"Message originally from a service account\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HIDDEN_SOURCE_OBJ {

score = 2.0;

description = \"UNIX hidden file/directory in path\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_PHPMAILER_SIG {

score = 0.0;

description = \"PHPMailer signature\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

WWW_DOT_DOMAIN {

score = 0.500000;

description = \"From/Sender/Reply-To or Envelope is \@www.domain.com\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_X_SOURCE {

score = 0.0;

description = \"Has X-Source headers\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HACKED_WP_PHISHING {

score = 4.500000;

description = \"Phish message sent by hacked Wordpress instance\";

disabled = false;

one_shot = true;

extra_groups \[

\"phishing\",

\]

}

HAS_XAW {

score = 0.0;

description = \"Has X-Authentication-Warning header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HAS_X_PHP_SCRIPT {

score = 0.0;

description = \"Has X-PHP-Script header\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

PHP_SCRIPT_ROOT {

score = 1.0;

description = \"PHP Script executed by root UID\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

PHP_XPS_PATTERN {

score = 0.0;

description = \"Message contains X-PHP-Script pattern\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_X_AS {

score = 0.0;

description = \"Has X-Authenticated-Sender header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

COMPROMISED_ACCT_BULK {

score = 3.0;

description = \"Likely to be from a compromised account\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

X_PHP_EVAL {

score = 4.0;

description = \"Message sent using eval\'d PHP\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_X_POS {

score = 0.0;

description = \"Has X-PHP-Originating-Script header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

HAS_WP_URI {

score = 0.0;

description = \"Contains WordPress URIs\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

ABUSE_FROM_INJECTOR {

score = 2.0;

description = \"Message is sent from a suspicios origin and showing signs of abuse, likely spam injected in compromised account\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_X_GMSV {

score = 0.0;

description = \"Has X-Get-Message-Sender-Via: header\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

FROM_SERVICE_ACCT {

score = 1.0;

description = \"Sender/From/Reply-To is a service account\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

ENVFROM_SERVICE_ACCT {

score = 1.0;

description = \"Envelope from is a service account\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

HAS_X_ANTIABUSE {

score = 0.0;

description = \"Has X-AntiAbuse headers\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

WP_COMPROMISED {

score = 0.0;

description = \"URL that is pointing to a compromised WordPress installation\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

MID_RHS_WWW {

score = 0.500000;

description = \"Message-ID from www host\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

scams {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

LEAKED_PASSWORD_SCAM_RE {

score = 0.0;

description = \"Contains BTC wallet address and malicious regexps\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

FREEMAIL_AFF {

score = 4.0;

description = \"Message exhibits strong characteristics of advance fee fraud (AFF a/k/a \'419\' spam) involving freemail addresses\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

INTRODUCTION {

score = 2.0;

description = \"Sender introduces themselves\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

SUSPICIOUS_MDN {

score = 2.0;

description = \"Message delivery notification should go to freemail or disposable e-mail, but message was not sent from a freemail address\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

BITCOIN_ADDR {

score = 0.0;

description = \"Message has a valid bitcoin wallet address\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

LEAKED_PASSWORD_SCAM {

score = 7.0;

description = \"Contains BTC wallet address and scam patterns\";

disabled = false;

one_shot = true;

extra_groups \[\]

}

}

}

body {

public = false;

disabled = false;

one_shot = false;

max_score = null;

min_score = null;

symbols {

HAS_ATTACHMENT {

score = 0.0;

description = \"Message contains attachments\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

R_PARTS_DIFFER {

score = 1.0;

description = \"Text and HTML parts differ\";

disabled = false;

one_shot = false;

extra_groups \[\]

}

}

}
