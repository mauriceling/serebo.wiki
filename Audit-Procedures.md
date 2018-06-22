There are three procedures for auditing SEREBO Black Box: (1) **Internal Consistency Audit**, which checks for accuracy within a given SEREBO Black Box; (2) **External / Internal Hash Audit**, which checks for consistency between an external hash file and data log hash in SEREBO Black Box; and (3) **Notary Audit**, which checks for records between SEREBO Black Box and SEREBO Notary.

### Procedure 1: Internal Consistency Audit
This checks for accuracy within a given SEREBO Black Box. Although SEREBO Black Box is designed to protect against retrospective modification / amendments, internal consistency within SEREBO Black Box cannot defend against a merticulously doctored SEREBO Black Box with the intention to fool. Here are the steps:

1. [[Operation: audit_count]] to check for the number of records between the two main data tables in SEREBO Black Box - Data Log table and Blockchain table. The number of records in both tables must be the same as a record into Data Log will generate a corresponding record in Blockchain. If the number of records are the same, it will further check for date time stamps between the corresponding records in these two tables, which must be the same. If either of these two checks failed, the SEREBO Black Box in question is internally inconsistent.

1. [[Operation: audit_datahash]] to check for consistency in the data log hash, given the data in other fields in Data Log table. When a log event is called to SEREBO Black Box, the logged data will be used to generate a corresponding data log hash and stored within the same record as the logged data. Hence, this step repeats the data log hash generation from the logged data and compares the newly generated data log hash with the stored data log hash in Data Log table. If the newly generated data log hash with the stored data log hash are different, the SEREBO Black Box in question is internally inconsistent; which can either suggests that a modification in the logged data has occurred or a corruption in SEREBO Black Box.

1. [[Operation: audit_data_blockchain]] to check for consistency in data log hash (in Data Log table) with the data in Blockchain table. In a log event, the generated data log hash (generated from the logged data) is recorded as data in Blockchain table. Hence, both tables should record the same data log hash. If different data log hashes are recorded in both Data Log table and Blockchain table, the SEREBO Black Box in question is internally inconsistent.

1. [[Operation: audit_blockchainflow]] to trace the decendency of blockchain records (also known as blocks). Blockchain table consists of seven crucial fields - (1) current date time stamp, which records the date time of log event; (2) random string generated for current event; (3) current hash; (4) date time stamp of the latest pre-existing event, which is the parent date time stamp; (5) parent random string; (6) parent hash; and (7) data, which is the data log hash. Each blockchain record represents a block. Hence, a line of block decendency can be established by tracing the current block's data to the child / descendant block. If this trace cannot be established, the SEREBO Black Box in question is internally inconsistent.

1. [[Operation: audit_blockchainhash]] to check for internal consistency in Blockchain table. The current hash is generated from four items - (a) parent date time stamp, (b) parent random string, (c) parent hash, and (d) data. Hence, if the hash generated from the four items (parent date time stamp, parent random string, parent hash, and data) differs from the recorded hash, the SEREBO Black Box in question is internally inconsistent.

### Procedure 2: External / Internal Hash Audit

### Procedure 3: Notary Audit

