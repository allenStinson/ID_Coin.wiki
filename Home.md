# ID-Coins

## Introduction

***

In order to defend double-spending attacks in Bitcoin, Satoshi Nakamoto designed and awarded incentives to those who contributed in preventing them. Similarly, in Bright-ID that works on decentralized unique IDs, incentives need to be designed and awarded to those who help securing the system against sybil attacks. Prevention of sybil attacks has always been sought through improvement of complicated algorithms. These algorithms function only with high numbers of trusted nodes and their connections.
Subsequently, there should be incentives in these projects for trusted nodes that flourish trust in the system by making connections to others. The ID project recognizes this essential requirement for incentives and aims to create and distribute incentive tokens called ID-Coins to those who prevent sybil attacks to Bright-ID, and, pave the path towards creating a decentralized unique ID system in the world of blockchain.
Activity Score
The incentives in the ID project should be paid to users according to their activity in making connections or vouching for others. Trust score can not represent activity, because, it results from the connections made by others or receiving a vouch. Vouching increases trust score for the vouchees. However, activity is not receiving a vouch, it is rather vouching for others.
Therefore, unlike trust score which increases when users receive a vouch, a new index called activity score increases when users actively vouch for others. In other words, trust score represents the uniqueness of IDs, while activity score is a representation of their active contribution to securing Bright-ID against sybil attacks and expanding the system which deserves receiving incentives. Subsequently, trust score has a limited range of zero to a full hundred percent, while, activity score can be increased indefinitely.
Moreover, different vouches receive altered amounts of activity scores. Vouchers gain more activity scores if they vouch for individuals earlier than others. So they are incentivised to vouch as soon as possible and recruiting new members to network. Vouches for fake IDs result in fines and exponential loss of activity score.

## The Trusted Zone

***

Bright-ID users who want to gain incentives by securing the system act as a trust spring that flourishes truthfulness in the environment. But there’s always a risk of some of them being sybil and not trustworthy. To eliminate this threat, a trusted zone with more difficult conditions is designed and tokens are awarded to users who accept these conditions and join the trusted zone.
In order to join the trusted zone, one has to provide collateral and his real photo hash to the smart contract that creates awards. These two requirements are utilized when and if users are reported as sybil by others. Reported users provide the actual picture behind their registered hash and a structured video to a limited number and randomly selected users of the trusted zone to have their IDs verified. And, collaterals help secure the system by being used as a fine for dishonest activities and also as an incentive for others who actively search for them.
In order to report a user in the trusted zone, one has to make a certain amount of deposit in the smart contract to support his claim. If the reported user turns out to be sybil, his whole collateral plus a part of the collateral owned by his vouchees are transferred to the reporter. Vice versa, If the report turns out to be false and the user proves to be honest, the reporter’s deposit is transferred to the user.
This report mechanism makes it costly enough for casual users to report others inattentively. Gaining the collateral of sybil accounts, on the other hand is encouraging enough even for large companies to design and implement highly sophisticated algorithms to find out and report fakes.
Unlike the open source algorithm that calculates trust scores in Bright-ID, New algorithms that are developed by these companies are neither public, nor open source. Consequently, sybil nodes that usually review the public algorithm and figure ways to get around them, have no access to these sophisticated algorithms and have no way to get around them. This process provides the zone with a security on a higher level.
It is essential to point out that not all Bright-ID users are required to join this trusted zone. Only those who seek gaining incentives and have no problem in providing the requirements will ultimately join.

## Blockchain Data

***

An open source algorithm runs periodically to observe all connections made and calculate activity scores for all users of the trusted zone. The algorithm tends to be too heavy and expensive to be run on blockchain since it processes all data regarding users, their connections, and their scores. Therefore, it is inevitable to have the algorithm run off-chain and then register the results on the blockchain. It is worth mentioning that all willing users are welcome to run the open source algorithm. A lot of companies and individuals are also probable to find it beneficial for themselves to run algorithms and announce sound and trustworthy activity score data for casual users.

Users are required to register their data on the blockchain themselves. This way, the heavy expenditures of saving data will be scattered over all users. Moreover, lack of a central entity who is responsible to gather and register the data will improve the decentralized nature of the project.

In order to prevent false data, users are encouraged to review the data input from all members and win their collateral in case they find any false data entry. These reports are valid if and only if a consensus of users verifies them. This mechanism makes sure that all registered data is sound. The time for saving data and reporting other users’ false data input is strictly limited. Consequently, in order to be eligible for receiving  tokens, users have to successfully register their activity score, and resolve all claims that might be reported against them in time. ID-coins are then awarded to all trust zone members according to their activity scores.

It seems to be beneficial if a team of delegates are designated and voted in by users in trusted zone to run the algorithms, announce and verify the results, and resolve the reports, the process will be simpler and more fluent.
The Verification process
Every time a user is reported to be fake, his public key and a random number is sent to a randomly selected willing users as jury. The reported user has to reveal to the jury the photo behind his photo hash and a short video scene depicting him while showing the random number. If all the information adds up, the report is proved wrong.

Every time two IDs are reported to be duplicate, both users need to attend a brief video conference, if the jury are convinced that the people behind those IDs are two separate individuals and match their photo hash, the report is proved wrong. There is also an opportunity for reported users to announce objections to jury’s decisions. In that case they should provide a bigger deposit so that their request can be checked by a higher number of randomly selected users.

The jury is incentivised with a fixed amount of the reporters’ deposit. The reported user will receive a part of the reporters deposit or collateral in case the report is proved wrong.

The last group of reports concern false activity scores. If a user’s activity score is reported as false by a number of users, and true by some others, the winning consensus will be incentivized by a percent of the tokens created each time. There are time limits for saving activity scores and for reporting false ones. Users who are proven to have added false activity scores will lose their eligibility for receiving coins in that turn and their collateral will be awarded to the reporters.
## Probable Questions

***

### What if a user runs out collateral?
In case a user’s collateral falls below the minimum amount, he will not be eligible for receiving coins, his ID will be deactivated in the trust zone, yet he is still able to reactivate his ID by providing the required collateral. The activity score, however, is not affected by collateral.
### What reduces collateral?
Reports that claim a user is either fake or duplicate, or has registered false activity score on the smart contract will put collateral at jeopardy. Unless the user provides essential evidence to prove the reports wrong, collateral will be at stake. Furthermore, vouching for fake IDs results in losing a part of the collateral for the voucher.
### How does vouching take place?
Every vouch in trusted zone is executed by users as a transaction. Transactions gas expenditures can be reduced if users buffer their vouches and then submit them all in one transaction so that they do not have to pay gas for every single vouch.


### Why we incentivizing people for their Activity score not their trust score?

We need people to be active in bringing their friends to the system. Expecting friends to encourage a user to vouch for them seems not to be logical.
Moreover people are more active if their activity benefits themselves rather than benefiting their friends or others.
also, trust score has a limited range. So the users with high trust scores would be less and less encouraged to be active.


***

