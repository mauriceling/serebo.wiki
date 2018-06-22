There are three procedures for auditing SEREBO Black Box: (1) **Internal Consistency Audit**, which checks for accuracy within a given SEREBO Black Box; (2) **External / Internal Hash Audit**, which checks for consistency between an external hash file and data log hash in SEREBO Black Box; and (3) **Notary Audit**, which checks for records between SEREBO Black Box and SEREBO Notary.

### Procedure 1: Internal Consistency Audit
This checks for accuracy within a given SEREBO Black Box. Although SEREBO Black Box is designed to protect against retrospective modification / amendments, internal consistency within SEREBO Black Box cannot defend against a merticulously doctored SEREBO Black Box with the intention to fool. Here are the steps:

1. [[Operation: audit_count]] to check for the number of records between the two main data tables in SEREBO Black Box - Data Log table and Blockchain table. The number of records in both tables must be the same as a record into Data Log will generate a corresponding record in Blockchain. If the number of records are the same, it will further check for date time stamps between the corresponding records in these two tables, which must be the same. If either of these two checks failed, the SEREBO Black Box in question is internally inconsistent.

1. [[Operation: audit_datahash]] to check for consistency in the data log hash, given the data in other fields in Data Log table. When a log event is called to SEREBO Black Box, the logged data will be used to generate a corresponding data log hash and stored within the same record as the logged data. Hence, this step repeats the data log hash generation from the logged data and compares the newly generated data log hash with the stored data log hash in Data Log table. If the newly generated data log hash with the stored data log hash are different, the SEREBO Black Box in question is internally inconsistent; which can either suggests that a modification in the logged data has occurred or a corruption in SEREBO Black Box.

1. [[Operation: audit_data_blockchain]] to check for consistency in data log hash (in Data Log table) with 

1. [[Operation: audit_blockchain]]

### Procedure 2: External / Internal Hash Audit

### Procedure 3: Notary Audit

