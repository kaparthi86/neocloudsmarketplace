# Neo Clouds — investor deck

**HTML deck:** `/investors.html`  
**Product:** https://neocloudsmarketplace.com  
**Contact:** https://neocloudsmarketplace.com/contact.html?intent=investor  
**Stage:** live product, pre-revenue  
**Ask:** Y Combinator standard deal, $500,000

This deck matches the product on December 30, 2026. It is a fundraising narrative, not an offer to sell securities.

## 1. What we make

Neo Clouds is a marketplace for unused GPUs and TPUs.

A provider lists a machine. A buyer compares hardware, region, and listed price, then reserves a window. The machine stays reservable only while the agent on that host is attested and online. The agent creates a user for that reservation and removes the user when the window ends.

## 2. Problem

AI teams need accelerators. A lot of capacity never reaches them. Idle GPUs and TPUs sit with independent providers, labs, and colos. Buyers chase quotes. Providers have no shared place to list a machine that is actually online.

## 3. Product today

| Surface | What a person can do |
|---|---|
| Home | See the reservation path and the current catalog |
| Marketplace | Compare chips, memory, fabric, region, and listed price |
| Reservation | Request a window. States are Requested, Access ready, Completed, Ended |
| Provider console | Register a node, run neo-agent, publish a listing |
| Contact | Providers, buyers, and investors write in through one form |

Example machines stay in the catalog so the listing shape is visible. They do not open a host. A live listing is the only path that hands over access.

Model preview returns a fixed sentence. It does not run a model on a GPU or TPU.

## 4. How access works

1. The provider registers a live node and runs neo-agent on the host.
2. The agent answers an attestation challenge tied to the hardware fingerprint.
3. The listing stays available only while that attested agent heartbeats.
4. A buyer reserves a window. The hold stays requested until the agent acknowledges it.
5. The agent creates a Linux user and key for that reservation.
6. The agent removes that user when the window ends, the buyer cancels, or the heartbeat goes stale.

Identity and liveness are separate. Attestation says which host answered. The heartbeat says the host is still there.

## 5. Stage

As of December 30, 2026:

| Measure | Value |
|---|---|
| Site | Live at neocloudsmarketplace.com |
| Public catalog | 3 example machines, 0 live machines |
| Accounts | 0 |
| Live nodes | 0 |
| Payments | Off |
| Revenue | $0 |

The next product step is the connect step: after access is ready, the buyer gets one card with the host, user, window, and a copyable SSH command. After that, one real provider host needs to stay online.

## 6. Market

The market is unused and independent accelerator capacity: GPUs and TPUs that are not sold as a hyperscaler's own fleet. Neo Clouds has not measured its share of that market. No market-size figure in this deck is a company result.

## 7. Business model

The intended model is a take rate on reserved hours, once billing is on. Payments are off today. The take rate is not set. Revenue is $0.

## 8. Competition

| Player | What they sell | Where Neo Clouds sits |
|---|---|---|
| Hyperscalers | Their own capacity | Independent supply, listed by the provider |
| GPU clouds such as CoreWeave and Lambda | Fleets they operate | A catalog across providers |
| Rental marketplaces such as Vast.ai and RunPod | Third-party machines | A live listing requires an attested agent on that host, and access is a user for that reservation |

## 9. The ask

Y Combinator invests $500,000: $125,000 on a post-money SAFE for 7%, and $375,000 on an uncapped MFN SAFE.

Use of the investment:

- Founders work on the company full time
- Bring the first provider hosts online
- Finish the buyer connect step
- Turn billing on only after a live reservation has completed

## 10. Risks

- Supply is still zero. The catalog shows example machines until a provider agent is online.
- A marketplace needs both a host and a buyer. The first completed live reservation is the proof.
- Payments are not built. Billing comes after access works.
- Larger clouds can cut price on their own fleets. Neo Clouds has to win on independent supply that is actually online.

## 11. Team

[Founder name, role, and one specific achievement.]

## 12. Contact

Write through https://neocloudsmarketplace.com/contact.html?intent=investor
