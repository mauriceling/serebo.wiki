**Problem scenario:** I am a researcher and I often generate data files as I go about my work. Take for example, an Excel file, _sampleTimeSeries.xlsx_, that I had generated on 15th May 2015. Three years later on 10th June 2018, how can I demonstrate that _sampleTimeSeries.xlsx_ had not been changed / edited since 15th May 2015? If I had the intention to change the file on 10th December 2016, I can safely set my computer clock back to 15th May 2015, change the file, and the date will still be 15th May 2015.

**Solution:** What if there is a way for me to log my file into a system, on 15th May 2015, and this record (the log statement) is not editable? To ensure that this record is not editable, it can be put on a blockchain. One of the most useful features of a blockchain is resistance against modification of data. 

This is where I thought of the concept of a data recorder based on blockchain and **SEcured REcorder BOx (SEREBO)** is born. The term "secured" refers to security against amendments or modifications rather than security against data theft. SEREBO consists of two components for secured data logging - **SEREBO Black Box** and **SEREBO Notary**.

## SEREBO Black Box
SEREBO Black Box is inspired by the black boxes (cockpit voice recorder and flight data recorder) in airliners. The intended purpose is to track and audit research records under the following premise - Given a set of data files, is there a system to log and verify that these files had not been changed or edited since its supposed creation?

SEREBO Black Box aims to address this issue by using several approaches. Firstly, the data files can be used to generate a file hash. It is very likely that an edit in the file will result in a different hash. Hence, if a file generates the same hash across two different points in time, it can be safely assumed that the file had not been edited during this time span. Secondly, the file hash has to be securely recorded with amendment protected. SEREBO records the hash and registers the hash into a blockchain. The main concept of blockchain is that the hash of previous (parent) block is concatenated with the data (file hash in this case) of the current block to generate a hash for the current block. Hence, as the blockchain grows, any amendments in earlier blocks can be easily detected - only amendments to the latest block cannot be detected. Therefore, the value of SEREBO lies in its use.

## SEREBO Notary
SEREBO Black Box, in itself, is insufficiently secured from modifications by the fact that it is a standalone unit. An easy method to increase the level of security is to have SEREBO Black Boxes periodically notarized by one or more independent notary / notaries. SEREBO Notary is a web application built on [Web2Py](http://www.web2py.com/) framework and exposes a set of XMLRPC web services so as to provide an independent agent / platform as a notary service.  

## Contents
1. [[Obtaining and Installing SEREBO]]
1. [[SEREBO Command Line Interface]]
1. [[SEREBO Black Box Operations]]
    1. [[Operation: append]]: Append data from text backup into an existing SEREBO Black Box
    1. [[Operation: backup]]: Backup SEREBO Black Box
    1. [[Operation: dump]]: Dump out data (text backup) from SEREBO Black Box
    1. [[Operation: fhash]]: Generate and print out hash of a file
    1. [[Operation: init]]: Initialize SEREBO Black Box
    1. [[Operation: intext]]: Insert a text string into SEREBO Black Box
    1. [[Operation: load]]: Load data from text backup into a new/clean SEREBO Black Box
    1. [[Operation: localcode]]: Generate a random string, and log this generation into SEREBO Black Box
    1. [[Operation: localdts]]: Get date time string
    1. [[Operation: logfile]]: Log a file into SEREBO Black Box
    1. [[Operation: ntpsign]]: Self-sign (self notarization) SEREBO Black Box using NTP (Network Time Protocol) Server
    1. [[Operation: searchmsg]]: Search SEREBO Black Box data log for a message
    1. [[Operation: searchdesc]]: Search SEREBO Black Box data log for a description
    1. [[Operation: searchfile]]: Search SEREBO Black Box data log for a file log
    1. [[Operation: selfsign]]: Self-sign (self notarization) SEREBO Black Box
    1. [[Operation: shash]]: Generate hash for a data string using SEREBO Black Box
    1. [[Operation: sysdata]]: Print out data and test hashes of current platform
    1. [[Operation: sysrecord]]: Record data and test hashes of current platform into SEREBO Black Box
    1. [[Operation: viewntpnote]]: View all self-notarization(s) by NTP time server for this SEREBO Black Box
    1. [[Operation: viewselfnote]]: View self-notarization(s) for current SEREBO Black Box
1. [[SEREBO Notary Operations]]
    1. [[Operation: changealias]]: Change alias for a specific SEREBO Notary registration
    1. [[Operation: notarizebb]]: Notarize SEREBO Black Box with SEREBO Notary
    1. [[Operation: register]]: Register SEREBO Black Box with SEREBO Notary
    1. [[Operation: viewsnnote]]: View notarization(s) by SEREBO Notary(ies) for current SEREBO Black Box
    1. [[Operation: viewreg]]: View current SEREBO Notary registrations for current SEREBO Black Box
1. [[Audit Operations]]
    1. [[Operation: audit_blockchainflow]]: Trace the decendency of blockchain records (also known as blocks) within SEREBO Black Box
    1. [[Operation: audit_blockchainhash]]: Check for accuracy in blockchain hash generation within SEREBO Black Box
    1. [[Operation: audit_count]]: Check for equal numbers of records in data log and blockchain in SEREBO Black Box
    1. [[Operation: audit_data_blockchain]]: Check for accuracy in data log and blockchain mapping in SEREBO Black Box
    1. [[Operation: audit_datahash]]: Check for accuracy of hash generations in data log within SEREBO Black Box
    1. [[Operation: audit_notarizebb]]: Check for SEREBO Black Box notarization records in SEREBO Notary
    1. [[Operation: audit_register]]: Check for registration between SEREBO Black Box and SEREBO Notary
    1. [[Operation: checkhash]]: Compare record hash from SEREBO Black Box with that in a file
    1. [[Operation: dumphash]]: Dump out record hash from SEREBO Black Box into a file 
1. [[Audit Procedures]]

## How to Cite SEREBO
If you used SEREBO, please cite the following source(s):
* Ling, MHT. 2018. [SEcured REcorder BOx (SEREBO) Based on Blockchain Technology for Immutable Data Management and Notarization.](https://github.com/mauriceling/mauriceling.github.io/wiki/SEcured-REcorder-BOx-%28SEREBO%29-Based-on-Blockchain-Technology-for-Immutable-Data-Management-and-Notarization.) MOJ Proteomics & Bioinformatics 7(6):169‒174.

## License
SEREBO is licensed under [GNU General Public License version 3](https://github.com/mauriceling/serebo/blob/master/LICENSE) for non-commercial or academic use only. A separate license must be obtained for commercial, non-academic, or for-profit use.

SEREBO uses [NTP library](https://pypi.org/project/ntplib/) by Charles-Francois Natali, and is under MIT License which is [compatible](http://www.gnu.org/licenses/license-list.html) with GNU General Public License version 3, to query NTP servers.