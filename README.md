import React, { useState, useEffect, useMemo, useRef, useCallback } from "react";
import {
  BookOpen, GraduationCap, Timer, Layers, Search, Settings, LogOut, Lock,
  ChevronLeft, ChevronRight, Bookmark, BookmarkCheck, CheckCircle2, XCircle,
  AlertTriangle, Plus, Pencil, Trash2, Download, Upload, RotateCcw, Sun, Moon,
  BarChart3, Library, Languages, Shield, Eye, EyeOff, FileJson, FileSpreadsheet,
  Users, Home, ArrowLeft, Save, X, Sparkles
} from "lucide-react";

/* ================= DATA ================= */
const SEED = {"questions": [{"id": 1, "question": "An Islamic bank sells equipment on deferred payment with the following contract terms: - Cash price: 100,000 - Total deferred price: 120,000, payable over 3 years in equal instalments. The contract discloses that the equivalent annual profit rate is approximately 6.27%. Which explanation is most accurate?", "options": {"A": "The contract is riba based because the bank used an equivalent annual rate similar to compound interest.", "B": "The contract is impermissible unless the internal calculations use a simple, not compound, profit rate.", "C": "The contract is riba based because linking profit to any annual rate - even for disclosure only - is prohibited.", "D": "The contract is permissible, since the Sharia basis is a fixed total price; the way profit is expressed is irrelevant so long as no extra is charged for delay in payment."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "A fixed deferred sale price is permissible. Expressing the profit as an equivalent annual rate for disclosure does not make the contract riba-based, provided no extra amount is charged for late payment.", "topic": "Murabaha", "topicUz": "Murobaha", "standard": "SS 8 (Murabaha)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 2, "question": "An Islamic bank granted a Qard Hasan (benevolent loan) to a customer. To manage its operational costs, the bank included a condition in the loan agreement requiring the customer to purchase an information technology service for a specified fee from a company affiliated with the bank throughout the loan period, at the prevailing market price. What is the Shariah ruling on this transaction?", "options": {"A": "Permissible, because the IT support service is a separate commercial transaction from the loan, and its price is at the market rate.", "B": "Not permissible, as it involves gharar (uncertainty) in the loan contract due to the uncertainty of the future level of service performance.", "C": "Not permissible, because stipulating a tied commercial transaction as a condition for the loan constitutes a prohibited conditional excess (riba).", "D": "Permissible, on the condition that the bank clearly discloses that this stipulation is made to help cover the administrative costs related to the loan."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "A lender may not stipulate an additional commercial benefit as a condition of Qard. The issue is the conditional benefit tied to the loan, not merely the market price of the service.", "topic": "Qard Hasan", "topicUz": "Qarzi hasana", "standard": "SS 19 (Qard)", "difficulty": "Easy", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 3, "question": "An Islamic real estate developer signs a 'Letter of Intent' with an institutional investor that contains a bilateral binding promise for both parties to enter into a fully specified Istisna contract for a particular office tower at a fixed price and delivery date, once the final building permit is issued by the municipality. What is the most accurate Shari'ah ruling of this arrangement?", "options": {"A": "A binding unilateral promise only, which is permissible.", "B": "A binding bilateral promise tantamount to a prohibited future contract.", "C": "A lawful promise that may be executed automatically with no new contract upon permit issuance.", "D": "A permissible promise because it is suspended on a permit that may not materialize."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "A bilateral binding promise by both parties to enter a fully specified future contract may become tantamount to a future contract. A fresh contract should be concluded at the relevant time.", "topic": "Istisna", "topicUz": "Istisno", "standard": "SS 11 (Istisna) / SS 49 (Wa'd)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 4, "question": "A regulatory authority seeks to establish rules for a financing product that enables clients to obtain services, such as travel packages, university education, and similar offerings. As a Shariah advisor serving on the Supreme Shari'ah Board of the State, evaluate the following options and determine the most appropriate contract structure for offering this product.", "options": {"A": "Sub-lease of specified tangible assets.", "B": "Murabahah transaction for services.", "C": "There is no correct option.", "D": "Sub-lease of services."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "Services such as education or travel are more appropriately structured through Ijarah/sub-lease of services, not through Murabahah, which is a sale-based contract.", "topic": "Ijarah", "topicUz": "Ijara", "standard": "SS 9 (Ijarah)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 5, "question": "ABC Institution requested Rahn (pledge) from its client to secure the debt in favour of the institution. Which of the following assets can be validly pledged:", "options": {"A": "None of the above.", "B": "Rent from an unspecified residential complex to be received in three months.", "C": "Produce from a farm that the client is currently negotiating to purchase.", "D": "Rent from a specified residential complex owned by the client to be received in three months."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "The pledged asset or right must be sufficiently identified and valid. Rent from a specified complex owned by the client is sufficiently connected and identifiable.", "topic": "Rahn / Pledge", "topicUz": "Rahn (garov)", "standard": "SS 39 (Rahn)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 6, "question": "What is the basic condition for exercising Khiyar Tafarruq al Safaqah (Option to revoke due to deal fragmentation)?", "options": {"A": "There is a deficiency in the remaining part of the contract.", "B": "The buyer is unaware that the contract will lead to fragmentation.", "C": "The buyer is aware that the contract will lead to fragmentation.", "D": "The absence of some of the Salam goods at the time of the Salam contract's due date."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "The option protects the buyer where the buyer was unaware that the transaction would be fragmented or partially ineffective.", "topic": "Khiyar", "topicUz": "Xiyor", "standard": "AAOIFI Khiyar standards", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 7, "question": "A credit rating agency sought to develop an index measuring the degree of conformity of sukuk issuances with the standards issued by the Accounting and Auditing Organisation for Islamic Financial Institutions (AAOIFI). In your capacity as a Shariah reviewer, identify the essential criteria that ensure an issuance's compliance with SS 17.", "options": {"A": "Sukuk shall be regarded as financial instruments representing the actual economic benefits derived from a real, income-generating asset portfolio.", "B": "The sukuk must be backed by real, tangible assets, with an undivided proportionate ownership interest (milkiyyah sha'riah) in those assets established in favour of sukuk holders to the greatest extent practicable. Returns shall be distributed in accordance with the actual performance of the asset portfolio underlying the contractual arrangement.", "C": "Legal transfer of ownership to the sukuk holders shall be duly recognised, notwithstanding that certain obligations arising therefrom - such as the liability to discharge real property taxes - may remain incumbent upon the originator. It is a condition that any purchase undertaking given by the originator be priced at the fair market value of the assets prevailing at the time of the undertaking's exercise.", "D": "(a) The sukuk holders must possess a legally recognised Shariah-compliant ownership interest (milkiyyah mu'tabarah) in the underlying assets, conferring upon them the right of recourse against such assets in the event of the originator's insolvency. Furthermore, the originator shall not guarantee the return of capital in sukuk structured on the basis of Musharakah, Mudarabah, or Wakalah bi Al-Istithmar. The underlying assets must be specifically identified and determined with sufficient precision so as to preclude uncertainty (jahalah), and any purchase undertaking (wa'd bi al-shira') shall be executed as a separate and independent instrument at the time of exercise."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "The complete SS 17 criteria require recognised Shariah-compliant ownership, recourse to underlying assets, no originator capital guarantee in partnership/agency sukuk, clear identification of assets, and separate purchase undertakings.", "topic": "Sukuk", "topicUz": "Sukuk", "standard": "SS 17 (Investment Sukuk)", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 8, "question": "Company \"AB\" launched a micro-takaful product via its digital application, with the objective of providing coverage for losses arising from risks encountered by workers engaged in the gig economy. The coverage terms stipulated that if the participant (mustamin) fails to notify the company of a road accident occurring in the course of their work within one month of the date of the incident, the company shall bear no liability for the resulting losses. The launch of this product incorporating such a condition is in conformity with the Shariah Standard on Takaful.", "options": {"A": "False", "B": "True"}, "type": "tf", "marked": "B", "verified": "B", "explanation": "This is a procedural claim-notification condition. Such conditions may be included in a takaful policy where they regulate liability for losses resulting from failure to notify.", "topic": "Takaful", "topicUz": "Takoful", "standard": "SS 26 (Islamic Insurance)", "difficulty": "Medium", "status": "review", "reviewNote": "Claim-notification sharti javobgarlikni to'liq soqit qilishi SS 26 talablariga muvofiqligini qo'lda tekshiring.", "source": "file"}, {"id": 9, "question": "A fintech platform plans to issue tokenised units in a rented residential building located in a GCC country. Each token represents an undivided ownership share in the building and a pro-rata share of its rental income. The platform will record ownership on a permissioned blockchain, allow secondary trading of tokens at market price, and distribute rent to token holders periodically.\n\nHowever, to 'enhance returns', the platform proposes the following structure:\n\n1. A fixed, pre-agreed 'income top-up' will be paid to token holders if actual rental income falls below a target rate. This is a stipulation in the underlying token sale transaction.\n\n2. The platform reserves the right to buy back tokens at nominal value on demand from investors at any time, regardless of the building's market value.\n\nWhich of the following best describes the Shariah issue, if any, in this structure?", "options": {"A": "The fixed \"income top-up\" and capital-guaranteed buyback convert the token into a de facto interest-bearing debt instrument.", "B": "The structure is fully Shariah-compliant because the tokens are asset-backed and recorded on a blockchain, and the buyback option simply provides liquidity to investors.", "C": "The structure is non-compliant because the underlying asset is real estate rather than commodities.", "D": "The only Shariah issue is using a permissioned (not public) blockchain."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "The fixed return top-up and nominal-value buyback create a guaranteed return and capital guarantee, making the token resemble an interest-bearing debt instrument rather than genuine ownership risk.", "topic": "Digital finance / fintech", "topicUz": "Raqamli moliya", "standard": "SS 17 (Investment Sukuk)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 10, "question": "A major Islamic bank wants to offer a “Salam FX hedge” product to farmers who will receive US-dollar export proceeds in 12 months. The proposed structure is:\n\n1. The bank enters a Salam with each farmer to buy 1,000 tons of Grade-A wheat, delivery after 12 months, at a price denominated in USD, payable in full and in advance on signing the Salam.\n\n2. Immediately after signing, the bank and farmer sign a “Side Letter” stating that at maturity the farmer may, with the bank’s consent, “settle the Salam” by paying back the USD amount received (plus a small “service fee”) instead of delivering wheat, so long as the farmer simultaneously sells his actual wheat to a third-party exporter.\n\n3. The bank markets it as a Shariah-compliant way to “lock in” the USD price of the farmer’s future crop, similar to a forward contract, without ever taking physical wheat.\n\nWhich is the most accurate Shari’ah assessment?", "options": {"A": "The structure is not compliant because the side letter effectively converts Salam into a cash-settled currency/price hedge, making the real delivery of wheat optional and turning the subject-matter into money rather than a genuinely deliverable commodity.", "B": "The structure is fully compliant, because Salam may be used as a hedge and nothing in Shari'ah Standard 10 forbids agreeing on cash settlement instead of commodity delivery.", "C": "The structure is impermissible unless the Salam capital is paid in kind (e.g., fertilizer) instead of money.", "D": "The structure is acceptable only if the “service fee” in the Side Letter is removed, otherwise it becomes an interest-like increment on the advanced price."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "Salam must remain a genuine sale of a deliverable commodity. A side letter that makes delivery optional and replaces it with repayment of money changes the substance into a cash-settled hedge.", "topic": "Salam", "topicUz": "Salam", "standard": "SS 10 (Salam)", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 11, "question": "An Islamic bank's asset management subsidiary runs a multi asset fund for private wealth clients on a joint Mudaraba basis and does the following to enhance capital protection: 1. Sets up a profit equalisation reserve (PER) from total realised profit before sharing between investors and the manager, with the manager free to waive part of its share to bolster the reserve. 2. Secures a voluntary first loss support of 10% of capital from an independent sovereign fund under a contract separate from the Mudaraba, with no fee and no recourse to the manager or investors. What is the Shariah ruling of the above scenario?", "options": {"A": "Impermissible, because PER implies an indirect capital guarantee by the Mudarib.", "B": "Permissible only if PER is funded exclusively from the Mudarib's share.", "C": "Impermissible, since the sovereign support removes investors' risk and must be rejected in all cases.", "D": "Permissible, because PER from total profit is allowed, and an undertaking from an independent sovereign party acting gratuitously is not recognised as guarantee from the Mudarib."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "A PER may be formed from total profit according to agreed rules. A gratuitous support undertaking from an independent third party is not treated as a capital guarantee by the Mudarib.", "topic": "Mudarabah", "topicUz": "Muzoraba", "standard": "SS 13 (Mudaraba) / SS 40", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 12, "question": "An Islamic reinsurance company wants to accept a reinsurance contract from a conventional insurance company. What is the Shariah ruling on this transaction?", "options": {"A": "Permissible with the approval of the Shariah supervisory board.", "B": "Not permissible because dealing with conventional insurance companies is prohibited.", "C": "Permissible if the contract is an Islamic reinsurance contract, the subject matter of the reinsurance is not prohibited, and there is no linkage between the insurances.", "D": "Not permissible unless there is a linkage between the contracts."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "The permissibility depends on the reinsurance contract itself being Islamic, the subject matter being permissible, and avoiding prohibited linkage between contracts.", "topic": "Takaful", "topicUz": "Takoful", "standard": "SS 41 (Islamic Reinsurance)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 13, "question": "For liquidity purposes, the IFI may retain a certain amount of the amounts deposited in investment accounts. In this case:", "options": {"A": "It is permissible for the IFI to invest this amount, and the profit earned must distribute according to the account's profit distribution percentages.", "B": "It is permissible for the IFI to invest this amount, and the profit earned must be transferred to the charity account.", "C": "It is permissible for the IFI to invest this amount without conditions.", "D": "It is permissible for the IFI to invest this amount, and all the profit earned belongs to the IFI."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "The retained amount remains related to the investment accounts, so profit from investing it must follow the relevant account profit distribution percentages.", "topic": "Mudarabah", "topicUz": "Muzoraba", "standard": "SS 40 (Profit distribution)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 14, "question": "The investment manager used a combination of Murabaha contracts with companies of high creditworthiness and an Arboun transaction to purchase a real estate asset, aiming to protect the capital. If the value of the real estate asset decreases significantly, what is the expected outcome?", "options": {"A": "There is no correct option.", "B": "The entire capital will be lost.", "C": "The property purchase will not be executed, and only the Arboun will be forfeited, while the capital remains protected under the Murabaha contract.", "D": "Investors will be obligated to purchase the asset at the previously agreed-upon price, despite the market decline. Investors may demand that the investment manager compensate for the loss from his personal funds, as real estate investments are generally not permitted by them."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "The Arboun arrangement allows the purchase not to proceed if the asset value falls, with the earnest money forfeited. The other capital remains protected through the Murabaha arrangement.", "topic": "Urbun", "topicUz": "Urbun", "standard": "SS 45 (Capital protection) / SS 53 (Arboun)", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 15, "question": "An Islamic bank wants to offer a “Green Auto Murabaha” product to retail customers, claiming full compliance with AAOIFI Shariah Standard No. 8 “Murabaha”. The structure is as follows:\n\n1. The customer selects an electric car from an approved dealer and signs a Murabaha application and undertaking to purchase with the bank.\n\n2. Based on this, the bank issues an internal approval and immediately signs a Murabaha Sale Agreement with the customer at cost plus profit, payable in 5-year instalments.\n\n3. Only after signing the Murabaha Sale Agreement does the bank issue a purchase order to the dealer and pay the dealer directly for the car; the car is then delivered straight from the dealer to the customer.\n\nWhich of the following is the most accurate Shari'ah assessment?", "options": {"A": "The structure is impermissible unless the bank also shares in any manufacturing or design risk of the car, because Shariah Standard 8 requires Murabaha to include construction risk similar to istisna'.", "B": "The structure is fully compliant because the bank pays the dealer directly and never charges interest.", "C": "The structure is acceptable only if the bank adds a clause stating that “constructive possession” of the car passes to the bank for a moment before it is on-sold to the customer, even if no separate purchase contract with the dealer is executed.", "D": "The structure is not compliant because the Murabaha Sale Agreement is concluded before the bank has actually acquired and borne risk of the car; the correct sequence is (i) customer undertakes to buy, (ii) bank purchases and takes ownership/risk from the dealer, then (iii) bank executes the Murabaha sale to the customer."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "Murabaha sale to the customer must occur only after the bank has purchased the car, taken ownership/possession, and borne risk. Signing the sale agreement before acquisition is not compliant.", "topic": "Murabaha", "topicUz": "Murobaha", "standard": "SS 8 (Murabaha)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 16, "question": "A government awards an Islamic bank an Istisna' contract to build a toll road on public land, with the price fixed in stages over 4 years. After one year, construction costs surge sharply due to new safety regulations imposed by the authorities, making the project substantially more expensive than originally priced.\n\nWhich is the most accurate Shari'ah assessment?", "options": {"A": "The price may only be decreased in favour of the government; upward adjustments are never allowed in Istisna'.", "B": "The contract must be cancelled and replaced with a new Istisna' whenever major price changes arise.", "C": "In exceptional circumstances the price may be increased and the term extended by mutual agreement, arbitration or litigation.", "D": "The price cannot be increased once agreed; any change would invalidate the Istisna', so the bank must bear all extra costs."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "In exceptional circumstances, the Istisna' price or term may be adjusted by mutual agreement or through arbitration/litigation. The contract does not have to be automatically cancelled.", "topic": "Istisna", "topicUz": "Istisno", "standard": "SS 11 (Istisna)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 17, "question": "In a period of high inflation, an Islamic bank decides to adjust staff salaries annually based on the country's official Consumer Price Index (CPI). The new HR policy states that (1) basic salaries are reviewed once a year and increased by a percentage that reflects the change in the CPI, (2) previously accrued items (such as past allowances or overdue entitlements) are not retro adjusted to the CPI, (3) once a salary amount becomes due but remains unpaid, it is treated as a fixed debt and not indexed to the CPI thereafter. What is the most accurate Shari'ah assessment of this CPI link?", "options": {"A": "Impermissible, because linking wages to the CPI is effectively repricing a debt by an index and resembles exchanging one debt for another.", "B": "Permissible, because the index is used only to periodically adjust future wage levels within an employment (ijarah) contract and does not re index fixed, already due salary debts.", "C": "Permissible only if all past arrears and outstanding debts are also indexed to the CPI so employees are not harmed by inflation.", "D": "Impermissible in all cases, since any use of a price index in setting wages and other commitments is based on speculative statistics and must be avoided."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "Indexing future wages in an employment contract is permissible where already due salary debts are not re-indexed. Due unpaid wages remain fixed debts.", "topic": "Indices", "topicUz": "Indekslar", "standard": "SS 27 (Indices) / SS 34 (Hiring of persons)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 18, "question": "An Islamic financial institution develops an innovative digital platform for Takaful and investments, and registers the platform's source code, analytical algorithms, and brand as intellectual property (IP) in its own name. After the platform gains traction, a global tech firm offers to buy the full IP rights in the code and brand for a significant price, while granting the Islamic institution a local-use licence in its home market. What is the Shariah ruling on selling these commercial IP rights?", "options": {"A": "Impermissible, because it involves selling a benefit detached from any tangible physical asset.", "B": "Impermissible, because the right of enjoyment cannot be separated from the underlying 'corpus' in such rights.", "C": "Permissible, because trademarks, authorship, invention, and innovations are recognised proprietary rights that may be sold or transferred for consideration, provided uncertainty, defect concealment, and fraud are avoided.", "D": "Impermissible, because intellectual property is not recognised as mal mutaqawwim and cannot be treated as property in Shariah."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "Recognised intellectual property and commercial rights may be sold or transferred for consideration, provided the transaction avoids uncertainty, concealment of defects, and fraud.", "topic": "Intellectual property", "topicUz": "Intellektual mulk", "standard": "SS 42 (Financial rights)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 19, "question": "An Islamic asset management company signs an investment agency (Wakala) agreement with a government waqf fund to invest its money in Shariah compliant equity and Sukuk portfolios. The structure and contract include:\n\n1. A fixed management fee of 1% per annum of net asset value, regardless of investment performance.\n\n2. The waqf fund itself separately takes a Takaful policy from an independent Takaful company, covering any capital loss beyond 10%, with all contributions paid by the fund from its own assets.\n\n3. A clause whereby the agent itself — which is 40% owned by the same bank sponsoring the endowment fund — undertakes full capital repayment at liquidation regardless of market results.\n\nWhat is the most accurate ruling of these arrangements?", "options": {"A": "Only Clause 1 is permissible, because Takaful constitutes an indirect capital guarantee and must be prohibited.", "B": "All three are impermissible, since a fixed fee contradicts the nature of investment agency.", "C": "All three stipulations are permissible, since a fixed fee is valid, Takaful is acceptable, and a guarantee is allowed with mutual consent.", "D": "Clauses 1 and 2 are permissible, but Clause 3 is impermissible because it makes the investment agent unconditionally guarantee capital."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "A fixed agency fee is valid and a separate Takaful policy taken by the principal may be acceptable. However, the investment agent may not unconditionally guarantee capital except in cases such as negligence, misconduct, or breach.", "topic": "Wakalah", "topicUz": "Vakola", "standard": "SS 46 (Investment Wakala)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 20, "question": "A client signs an 'Urbun sale contract with a car dealer for a specific car and pays 10,000 SAR as 'Urbun, to be counted toward the price if he completes the purchase within five days. If he does not proceed, 'the dealer may sell the car to someone else and keep the entire 'Urbun, even if he sells it at a higher price than agreed with the first client.' What is the most accurate Shari'ah ruling on the dealer keeping the full 'Urbun in this case?", "options": {"A": "Fully permissible, even if the dealer earns extra profit from the second buyer.", "B": "Permissible in principle, but it is recommended that the dealer return any excess of the 'Urbun over his actual loss.", "C": "Impermissible unless the car is sold at a loss.", "D": "Impermissible, because the 'Urbun must be fully refunded once the car is resold."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "In an 'Urbun sale, if the buyer does not complete the purchase within the agreed period, the seller is entitled to forfeit the earnest money. Resale at a higher price does not invalidate that right.", "topic": "Urbun", "topicUz": "Urbun", "standard": "SS 53 (Arboun)", "difficulty": "Medium", "status": "review", "reviewNote": "Sotuvchi haqiqiy zarardan ortiq urbunni ushlab qolishi bo'yicha SS 53 dagi tavsiyaviy qoidani tekshiring (A vs B).", "source": "file"}, {"id": 21, "question": "An investor buys gold bars for cash via an Islamic brokerage platform, paying the price immediately today, while delivery of the bars into a secure vault and recording them to his account occurs after two business days (T+2). Which ruling is more accurate?", "options": {"A": "Not permissible, since gold-for-cash trades must involve spot mutual possession in the same session (T+0).", "B": "Permissible, because a short T+2 delay in delivery is acceptable according to the norms."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "Gold-for-cash transactions require spot mutual possession in the contract session. Delaying delivery and account recording to T+2 does not satisfy this requirement unless valid spot possession is achieved.", "topic": "Gold and currency exchange", "topicUz": "Oltin va valyuta", "standard": "SS 57 (Gold) / SS 1 (Currencies)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 22, "question": "Which of the following applications of set-off is not permissible according to the Shari'ah standards?", "options": {"A": "The institution stipulates in the Murabahah financing agreement that, if the customer defaults in paying two or more instalments, the institution shall have the right to recover the due amounts from any of the customer's accounts held with the institution, whether current or investment accounts.", "B": "The institution recovers the amounts due from the customer by entering into a new Tawarruq transaction with him, and uses the proceeds of that transaction to settle the previous debts automatically, without providing the customer with an opportunity to use the amount at his discretion.", "C": "The institution consolidates the various accounts of a defaulting customer into a single account and effects set-off between the amounts due and the balance of that account, in accordance with a prior agreement with the customer.", "D": "The institution sets off the amounts due from the customer arising from the use of a credit card based on Qard Hasan against the balance in the customer's current account with the same institution, pursuant to a prior agreement with the customer."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "A new Tawarruq transaction cannot be used merely to settle previous debts automatically without giving the customer disposal over the proceeds. That arrangement is not a permissible set-off application.", "topic": "Set-off", "topicUz": "Hisob-kitob (muqossa)", "standard": "SS 4 (Set-off)", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 23, "question": "The capital of Salam may be:", "options": {"A": "a fungible good.", "B": "All options are true.", "C": "a general usufruct of a particular asset", "D": "a nonfungible good."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "The capital of Salam may take different valid forms, including fungible goods, nonfungible goods, and a usufruct, provided the requirements of Salam capital are satisfied.", "topic": "Salam", "topicUz": "Salam", "standard": "SS 10 (Salam)", "difficulty": "Easy", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 24, "question": "An e-wallet service provider allows users to transfer local fiat currency within the jurisdiction. The provider charges a fee to the user only if the transfer successfully reaches its intended recipient. If the transfer fails, the e-wallet does not charge any fee, even if the failure was not due to any fault on its part and despite doing its best to execute the transfer. Which of the following categorizations most appropriately describes this arrangement?", "options": {"A": "Ju'alah", "B": "There is no correct option", "C": "Hawalah bil Ujrah", "D": "Wakalah bil Ujrah"}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "The fee is conditional on achieving a specified result. This is characteristic of Ju'alah, where the reward is earned upon successful completion of the task.", "topic": "Ju'alah", "topicUz": "Ju'ala", "standard": "SS 15 (Ju'alah)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 25, "question": "If either party to a dispute does not appoint an arbitrator on its behalf in performance of the arbitration clause in the contract, in this case:", "options": {"A": "The arbitrator appointed by the other party is sufficient.", "B": "Arbitration is precluded, and the matter shall be taken to the court.", "C": "The other party may appoint an arbitrator from its own side.", "D": "The other party may apply to the court to appoint an arbitrator on behalf of the declining party."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "Where a party refuses or fails to appoint its arbitrator, the other party may seek court assistance to appoint an arbitrator on behalf of the declining party.", "topic": "Arbitration", "topicUz": "Arbitraj", "standard": "SS 32 (Arbitration)", "difficulty": "Easy", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 26, "question": "................ is incidental change in personal traits which leads to loss of competence and induce mal-disposition.", "options": {"A": "Contingent Incidents (force majeure majeure).", "B": "Defects of will.", "C": "Heavenly Incidents.", "D": "Obstructions to Legal Capacity."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "The definition refers to contingencies or obstructions affecting legal competence, not ordinary force majeure, defects of will, or heavenly incidents.", "topic": "Contracts (general)", "topicUz": "Shartnomalar (umumiy)", "standard": "", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 27, "question": "The institution may utilise the following methods to calculate and account for profits in its books:", "options": {"A": "The calculation method that determines profit for the entire period on the basis of an annualised percentage of the total amount of financing provided.", "B": "The calculation method that determines profit on the basis of an annualised percentage of the amount of financing outstanding according to an amortised payment schedule.", "C": "All the options mentioned are available to the institution.", "D": "The internal accounting treatment of profit by linking it to the initial instalments."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "The listed methods are accounting/calculation methods available to the institution, provided the underlying transaction remains Shari'ah-compliant and no prohibited increase for delay is charged.", "topic": "Murabaha", "topicUz": "Murobaha", "standard": "SS 47 (Profit calculation)", "difficulty": "Medium", "status": "review", "reviewNote": "Barcha hisoblash usullari (C) SS 47 bo'yicha ruxsat etilganligini tekshiring.", "source": "file"}, {"id": 28, "question": "If the item sold per a sale with earnest money (bay' al-'Arbun) is destroyed before delivery to the purchaser, then (Choose the correct statement):", "options": {"A": "There is no correct option.", "B": "The amount is deducted from the total sale price, and the seller is required to deliver another unit of the same kind and type as the destroyed item.", "C": "The seller retains 'Arbun.", "D": "The contract stands cancelled and the 'Arbun is returned to the purchaser."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "If the sold item is destroyed before delivery, the sale cannot be completed. The contract is cancelled and the earnest money is returned to the purchaser.", "topic": "Urbun", "topicUz": "Urbun", "standard": "SS 53 (Arboun)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 29, "question": "If the lessor stipulates his right to terminate the ijarah contract due to the lessee's infringement upon the rights of neighbours, and the infringement actually occurs but the lessee reconciles with the affected neighbours before the lessor exercises his right of termination, the lessor may terminate the contract, as the infringement upon the rights of neighbours constitutes a breach of the agreed-upon condition.", "options": {"A": "True", "B": "False"}, "type": "tf", "marked": "B", "verified": "B", "explanation": "The statement is not accurate. If the breach is remedied before the termination right is exercised, the lessor should not terminate merely on the basis of the earlier cured breach.", "topic": "Ijarah", "topicUz": "Ijara", "standard": "SS 9 (Ijarah)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 30, "question": "An IFI appointed an Investment Management company to manage a real estate investment portfolio. The IFI also appointed a debt collection company that is a majority-owned subsidiary of the Investment Management Company to collect the rentals due. The IFI wishes to request the debt collection company to volunteer to guarantee any loss of capital; on the basis that such guarantee is impermissible only when it is undertaken by the Investment Agent. As for Service Agent he/it is allowed to guarantee such loss under a transaction independent from the Wakalah transaction. You, as the Shari'ah Advisor have ruled, according to AAOIFI's Shari'ah Standards that the basis presented by the IFI is:", "options": {"A": "True", "B": "False"}, "type": "tf", "marked": "B", "verified": "B", "explanation": "The basis is not correct because a capital guarantee by a third party must be genuinely independent. A majority-owned subsidiary of the investment manager is not sufficiently independent for this purpose.", "topic": "Wakalah", "topicUz": "Vakola", "standard": "SS 46 (Investment Wakala)", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 31, "question": "An Islamic bank issues a standby import LC and charges 1.2% per quarter of the LC amount labelled \"administrative processing fee.\" Which option is most accurate?", "options": {"A": "All fees are fine because they are disclosed and customary.", "B": "A fixed processing fee is permissible if it covers actual direct costs, but the recurring % fee is not permissible as it is priced for the guarantee aspect rather than genuine service costs.", "C": "Any fee at all is prohibited unless the LC is bundled with murabahah finance.", "D": "Re labelling the LC as wakalah makes the % charge automatically permissible."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "A genuine service or processing fee may be charged for actual work/costs. A recurring percentage fee based on the LC amount is not permissible when it effectively prices the guarantee.", "topic": "Kafalah / Guarantee", "topicUz": "Kafolat", "standard": "SS 5 (Guarantees) / SS 14 (LC)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 32, "question": "[Beginning of question text unclear — please upload a clearer image] base prospectus include: • Sukuk holders own units in a project company SPV that in turn holds (i) operational plants, (ii) development stage projects, and (iii) some cash and receivables; tangible and usufruct assets are expected (but not contractually maintained) to be \"around 40-60%\" of total assets over time. • The sovereign (as project off-taker) signs 20 year power purchase agreements (PPAs) and also provides a \"liquidity support undertaking\" to buy any Sukuk offered back at par (face value) at quarterly dates, \"to enhance secondary market liquidity.\" • Marketing calls this: \"Tradeable green Sukuk with downside protection through a sovereign buyback window at par.\" Which is the most accurate Shari'ah assessment of this structure?", "options": {"A": "Non-compliant while the Musharakah Sukuk can be tradeable so long as they represent co ownership in a pool where tangible/usufruct assets dominate over cash and debts, a binding sovereign undertaking to buy Sukuk at par creates an implicit guarantee of nominal value that contravenes the prohibition on guaranteeing Sukuk face value.", "B": "Impermissible in all cases, because any secondary market trading of Sukuk that include receivables is treated as trading in debts and is prohibited.", "C": "Problematic if tangible assets ever fall below 33% of total assets; as long as they stay above that threshold, par value buybacks are acceptable.", "D": "Fully compliant: Musharakah Sukuk backed by real assets are always tradeable; a par value sovereign buyback window is simply a liquidity feature, not a guarantee."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "Secondary trading may be permissible where the Sukuk represent genuine co-ownership in a pool dominated by tangible/usufruct assets. However, a binding par-value buyback undertaking creates an impermissible capital guarantee.", "topic": "Sukuk", "topicUz": "Sukuk", "standard": "SS 17 (Investment Sukuk)", "difficulty": "Hard", "status": "review", "reviewNote": "Savol matnining boshi asl faylda tushunarsiz — to'liq matnni tiklab, javobni qayta tekshiring.", "source": "file"}, {"id": 33, "question": "An Islamic fintech firm in Saudi Arabia launches a super-app digital wallet offering three core services:\n\n1. a current \"wallet account\" (contractually defined as a Qard from the user to the institution),\n2. a prepaid payment card,\n3. a Sharia-compliant Buy-Now-Pay-Later (BNPL).\n\nAfter strong user growth, the firm introduces a liquidity incentive program:\n\n1. Any client who maintains an average monthly balance of at least SAR 20,000 in the current wallet for 3 consecutive months:\n   • is automatically upgraded to \"Premium Tier\" in the app and\n   • receives:\n      - 1% cashback on all purchases made via the prepaid card (funded from the general marketing budget).\n      - Full waiver of ATM cash withdrawal fees at the firm's own ATMs and partner bank ATMs.\n2. BNPL customers who do not keep balances in the current wallet do not receive these benefits, even if their Murabaha transaction volume is high.\n\nManagement justifies the structure as follows:\n\n• The cashback is \"linked to spending volume, not to deposits.\"\n• The ATM fee waiver is \"just a waiver of a right to charge.\"\n• Both are \"funded from the marketing budget, not from loan income.\"\n\nAs a Sharia adviser applying AAOIFI standards, and with reference to Sharia Standard No. 19 \"Loan (Qard)\", which assessment is most accurate?", "options": {"A": "Only the ATM fee waiver is impermissible because it is linked to the current account, while cashback is acceptable as it is calculated as a percentage of purchases, not balance.", "B": "The entire program is permissible because cashback is tied to card spending, fee waivers are merely relinquishing a fee, and the source of funding is marketing, not loan returns.", "C": "The very fact that both cashback and ATM fee waivers are accessible only by qualifying for a Premium Tier that is itself conditional on maintaining a minimum balance in a current (Qard) account makes both benefits a “conditioned benefit on a loan”, thus falling under prohibited Riba al-Qard according to SS 19, even if budgeted as marketing spend.", "D": "Only the cashback is prohibited as a monetary increase on the Qard, whereas the ATM fee waiver is allowed as a necessary banking service for current account holders."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "Both benefits are conditional on maintaining a minimum Qard balance. A benefit conditioned on a loan is prohibited, regardless of whether the benefit is funded from marketing or described as a spending-linked reward.", "topic": "Digital finance / fintech", "topicUz": "Raqamli moliya", "standard": "SS 19 (Qard)", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 34, "question": "A digital Islamic bank launches a “Buy Now, Pay Later” feature in its mobile app in partnership with a fintech. At checkout, the flow works as follows: when the customer selects instalments, the platform first pays the merchant in full, then immediately presents the customer with a “payment plan agreement” consisting of: (1) a deferred Murabahah sale between the bank and the customer at a marked-up price, and (2) a clause requiring the customer to open a fee-based “digital wallet” with the bank for one year as a condition for being granted the Murabahah, even though the wallet is not operationally needed for the instalment plan. What is the most accurate characterization of the combining of contracts in this setup?", "options": {"A": "The combination is valid, because the Murabahah contract is separate from the wallet contract, even if performance of one is made conditional on the other.", "B": "The combination is permissible as long as the wallet fee is below the standard market fee for similar services and no “interest” terminology appears in the documents.", "C": "The combination is only impermissible if the merchant is also a party to the wallet contract, since that would create conflicting obligations.", "D": "The combination is impermissible, because forcing the customer into an unrelated, fee-based service as a condition for granting the Murabahah effectively turns those wallet fees into an extra gain tied to the debt."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "The wallet service is unrelated and operationally unnecessary. Making it a condition for granting Murabahah turns the fee into an extra benefit connected to the debt.", "topic": "Digital finance / fintech", "topicUz": "Raqamli moliya", "standard": "SS 8 (Murabaha) / SS 25 (Combination)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 35, "question": "A digital Takaful operator offers a “family health Takaful” plan through its mobile app, with monthly contributions charged to the customer's card. The policy documents state that:\n\n1. all contributions are treated as donations to the participants' risk fund,\n2. the operator earns a fixed Wakalah fee for managing operations,\n3. any underwriting surplus, if any, is distributed annually to all participants pro rata to their contributions.\n\nLater, the fund suffers a large deficit due to an unexpected pandemic event that was under-protected by re Takaful. The operator decides to extend an interest free loan (Qard Hasan) to the participants' fund to cover part of the shortfall, to be repaid from future surpluses. It then proposes to charge a “funding and arrangement fee” calculated as a percentage of the loan amount, booked for the shareholders' account. What is the most accurate Shari'ah assessment of this fee in a Takaful framework?", "options": {"A": "Permissible, since it is labelled as an arrangement fee and compensates the operator for the effort of sourcing liquidity.", "B": "Permissible as long as it is not called “interest” and the total fee remains below the standard market charge for similar funding services.", "C": "Impermissible, because an interest free loan to the participants' fund cannot generate any variable financial benefit for the operator that is linked to the loan amount.", "D": "Permissible if a majority of participants explicitly approve it via the general meeting or in app consent."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "A Qard Hasan must not generate a financial benefit for the lender. A percentage fee linked to the loan amount is an impermissible benefit from the loan.", "topic": "Takaful", "topicUz": "Takoful", "standard": "SS 26 / SS 19 (Qard)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 36, "question": "An Islamic bank's app offers \"instant cash\" through Tawarruq. The bank buys metal stored in foreign warehouses on deferred terms, allocates specified quantities to each customer with full details shown in the app, then the contract requires the customer to irrevocably appoint the bank to immediately sell that metal to a pre-identified third party that regularly trades with the bank, with the proceeds credited to the customer without any real ability for him to possess or dispose of the commodity. What is the main Shariah defect under the Tawarruq Standard?", "options": {"A": "Linking the deferred purchase to an immediate sale to a pre-arranged third party through an irrevocable agency to the bank, effectively depriving the client of genuine possession and disposal and approximating the prohibited 'Inah sale.", "B": "The bank's purchase of the commodity on a deferred-payment basis in Tawarruq.", "C": "Using metals stored in foreign warehouses for Tawarruq transactions.", "D": "Using electronic registration of ownership via certificate numbers instead of physical transfer of the commodity into the customer's custody."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "The defect is the pre-arranged, effectively automatic sale through an irrevocable agency, which deprives the customer of genuine possession/disposal and makes the structure resemble prohibited 'Inah.", "topic": "Tawarruq", "topicUz": "Tavarruq", "standard": "SS 30 (Tawarruq)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 37, "question": "A B2B e-commerce platform allows retail traders to list hundreds of wholesale items in their in-app shop at fixed prices, even though they do not own any of these items at the time of listing and hold no inventory, relying instead on buying from suppliers only after customer orders are received and paid for. The platform's controls do not guarantee compliance with the rules of Salam and Istisna. What is the Shariah ruling on this practice?", "options": {"A": "Not permissible, because it constitutes selling what one does not own at the time of the transaction.", "B": "Permissible if the trader can usually source the goods from suppliers when needed.", "C": "Not permissible only if the listed platform prices exceed prevailing market prices.", "D": "Permissible, because the trader intends to acquire the goods later when orders come in."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "A trader may not sell items that he does not own or possess unless the transaction is structured under valid exceptions such as Salam or Istisna with their required controls.", "topic": "Electronic contracts", "topicUz": "Elektron shartnomalar", "standard": "SS 18 (Possession) / SS 38 (Online dealings)", "difficulty": "Easy", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 38, "question": "An Islamic bank launches a fully digital credit card through its mobile app, marketed as Sharia compliant. The card offers up to 10% monthly cashback on purchases, capped at USD 50 per month, provided monthly spending exceeds USD 500. The terms state that the cashback is funded from the bank's marketing budget, that cardholders do not pay any additional fee or higher profit rate because of the cashback feature, and that the bank may amend or terminate the programme in future. At the same time, the bank runs a recurring promotional draw for cardholders, where every customer whose monthly spend exceeds USD 1,000 is automatically entered into a prize draw, with no separate entry fee, and with no increase in prices or card fees due to the draw. As a Sharia adviser the bank, what is the most accurate assessment of this programme's compliance with AAOIFI's standards on payment cards and on competitions and prizes?", "options": {"A": "The cashback is impermissible because it is “guaranteed” up to 10% monthly, whereas the promotional draw is permissible as an advertising tool that is not tied to any monetary consideration from customers.", "B": "The cashback is permissible as a gift from the bank, but the prize draw is impermissible because entry is conditional on reaching a minimum spending threshold.", "C": "Both the cashback and the prize draw are permissible: the cashback is treated as a gift or discount for which card fees are not increased, and the draw qualifies as a marketing prize so long as no extra fee is charged and prices are not inflated for the sake of the prize.", "D": "Both the cashback and the prize draw are impermissible, because linking financial benefits to spending volume constitutes a guaranteed return on a debt, which violates the rules of qard and cards."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "Cashback funded by the bank without increasing fees or prices may be treated as a gift/discount. A promotional draw can be permissible where no separate consideration is charged and prices/fees are not inflated.", "topic": "Digital finance / fintech", "topicUz": "Raqamli moliya", "standard": "SS 2 (Cards)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 39, "question": "An institutional arbitration centre specialising in Islamic finance disputes operates a digital platform through which parties file arbitration requests for cross border Sukuk and Murabahah contracts. In one case, the investors stipulate that all arbitrators must be Muslims specialised in Islamic financial jurisprudence, while the Sukuk issuing Islamic bank requests appointing a non Muslim international legal expert due to his experience in cross border insolvency laws. The centre's rules require that the number of arbitrators be odd, that each party appoint one arbitrator, and that these two then jointly appoint a presiding (chair) arbitrator. The arbitration document also stipulates that the award must comply with Shariah and not contradict its rulings. What is the most Sharia compliant position regarding the composition of the arbitral tribunal in this case?", "options": {"A": "It is permissible to appoint a non Muslim arbitrator in cases of a specific need, provided that the arbitrator remains bound to decide in accordance with Shariah and does not issue an award that contravenes it, while also maintaining an odd number of arbitrators and appointing the chair by agreement of the arbitrators.", "B": "It is never permissible to appoint a non Muslim arbitrator in Islamic finance disputes, even in cases of need or necessity, because being Muslim is a pillar of valid arbitration.", "C": "It is impermissible to stipulate an odd number of arbitrators; they must be even so that an external judge can break any tie, in line with court litigation rules rather than arbitration rules.", "D": "It is permissible to appoint a non Muslim arbitrator only if he acts as sole presiding arbitrator, since the chair does not need to be Muslim as long as national law allows it."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "A non-Muslim arbitrator may be appointed where there is a specific need, provided the award remains bound by Shari'ah and the tribunal formation follows the arbitration rules, including an odd number and appointment of the chair.", "topic": "Arbitration", "topicUz": "Arbitraj", "standard": "SS 32 (Arbitration)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 40, "question": "An Islamic bank enters into an Istisna contract for a new core digital banking system to be delivered in 12 months. Six months later, new national regulations prohibit the use of the key underlying technology on which the system is being built, making implementation in the originally agreed form legally impossible unless major, unexpected and costly modifications are made. Which ruling is most accurate?", "options": {"A": "The contract remains fully binding on both parties, and the developer must bear all extra modification costs with no right to adjust the price", "B": "The bank must proceed with the original contract, since changes in law are not considered a contingent incident under Shariah.", "C": "The bank loses any option and must pay the full price, as systemic regulatory risk always lies with the purchaser in Istisna.", "D": "The will resort to a mutual settlement, arbitration or the judiciary because the external contingent event has rendered performance as initially agreed impossible or excessively onerous beyond normal expectations."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "A major external regulatory change can be treated as a contingent event making performance impossible or excessively onerous. The parties may resolve it by settlement, arbitration, or judicial determination rather than forcing the original terms unchanged.", "topic": "Istisna", "topicUz": "Istisno", "standard": "SS 11 (Istisna)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 41, "question": "An e commerce company signs a contract with an Islamic bank to provide a payment gateway on its website. When a customer completes shopping on the merchant's site, the system shows a final page with the full item details, price, and shipping cost, and asks the customer to click \"Pay now.\" After clicking, he is redirected to the Islamic bank's payment page, which displays an identical order summary and a \"Confirm payment\" button. When he clicks \"Confirm payment,\" the merchant's site immediately displays: \"Contract successfully concluded,\" while the funds are actually credited to the merchant's account at the bank one hour later due to automated clearing procedures. At which point is the sale contract concluded between the customer and the merchant?", "options": {"A": "When the customer clicks \"Pay now\" on the merchant's site before redirection to the gateway.", "B": "When the customer clicks \"Confirm payment\" on the Islamic bank's page, as a matching acceptance to the offer within the electronic contract session.", "C": "When the funds are actually credited to the merchant's account after clearing.", "D": "When the customer adds the item to the shopping cart on the merchant's site."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "The sale is concluded when the customer's acceptance matches the merchant's offer in the electronic session. Settlement/clearing of funds is a later payment process, not the moment of contract formation.", "topic": "Electronic contracts", "topicUz": "Elektron shartnomalar", "standard": "SS 38 (Online dealings)", "difficulty": "Easy", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 42, "question": "An Islamic bank faces severe liquidity stress and is judicially declared bankrupt under local regulations. Its statement of affairs shows: • Current account balances of retail and corporate clients. • Unrestricted Mudaraba investment accounts managed on behalf of investment account holders. • Segregated investment funds/portfolios which the bank manages as a fee-based investment agent without owning the underlying assets. Which of the following must be included in the bankruptcy estate and subjected to division among creditors?", "options": {"A": "Only current accounts.", "B": "Current accounts and Mudaraba investment accounts, but not the assets of segregated portfolios.", "C": "Only segregated investment portfolios, as they are most valuable", "D": "All three: current accounts, Mudaraba investment accounts, and segregated portfolios."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "Current account funds are loans to the bank and fall into the bank's estate, with account holders having creditor claims. Mudaraba investment accounts and segregated agency portfolios are held on a trust/agency basis and should not be divided among the bank's general creditors.", "topic": "Insolvency", "topicUz": "To'lovga qobiliyatsizlik", "standard": "SS 43 (Insolvency)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 43, "question": "An Islamic bank markets an IPO by publishing overly optimistic financial reports that do not reflect the company's true condition. A client buys the shares relying on those reports, then discovers they were misleading. Which Shari'ah characterization is most accurate for the bank's conduct?", "options": {"A": "Concealment of defect by action.", "B": "Pure excessive pricing without misrepresentation.", "C": "Misrepresentation by word regarding the subject matter's attributes.", "D": "A non-binding promise with no legal effect."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "Publishing misleading financial reports is a verbal/written misrepresentation about the attributes and condition of the subject matter, not merely high pricing or a non-binding promise.", "topic": "Khiyar", "topicUz": "Xiyor", "standard": "AAOIFI Khiyar standards", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 44, "question": "The owner of a date-palm farm enters into a Musaqa contract with a worker, under which the worker handles irrigation and care until the end of the season. They agree that the owner will receive \"all dates that are harvested, then dried and packed for storage,\" while the worker will receive \"all dates sold fresh directly from the trees to visitors during the season.\" What is the most accurate Shari'ah ruling on this mode of distribution?", "options": {"A": "Permissible if the worker personally carries out the fresh-date sales.", "B": "Impermissible only if this causes clear financial harm to the worker in some seasons.", "C": "Not permissible; each party's share must be an undivided proportional share of the entire produce, not tied to a specific type or marketing channel only.", "D": "Permissible because it is a practical division between fresh retail sales and stored production."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "In Musaqa, each party's entitlement must be an agreed undivided proportional share of the produce. Assigning one category or sales channel to one party and another category to the other is not valid.", "topic": "Musaqat", "topicUz": "Musoqot", "standard": "SS 50 (Musaqat)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 45, "question": "A retail trader purchases a \"container of premium first grade dates.\" The contract and invoice state that all quantities are \"first grade, export quality.\" When the container is opened at the customs warehouse, it is discovered that a substantial portion of the cartons contain mixed second and third grade dates along with first grade, even though all dates are edible. Which option applies?", "options": {"A": "He has no option as long as the dates are consumable.", "B": "He has only the option of session (khiyar al majlis) as long as he is still at the port.", "C": "He has the option upon non conformity.", "D": "He only has the option for technical defect."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "The goods do not conform to the agreed description of first grade export quality. The buyer therefore has an option based on non-conformity with the contractual specification.", "topic": "Khiyar", "topicUz": "Xiyor", "standard": "AAOIFI Khiyar standards", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 46, "question": "A regional Islamic bank in 2026 launches a \"gamified savings app\" targeting youth. The app offers: • A Shari'ah compliant wallet (qard-based current account) with no guaranteed return. • Users earn \"spin tokens\" every time they top up or maintain a minimum monthly balance; these tokens are used in a weekly digital wheel-of-fortune draw for prizes (smartphones, Umrah packages, cash vouchers). • Customers who do not maintain the minimum balance receive no tokens and cannot enter the draw. • The bank justifies the campaign as \"a halal loyalty programme with free prizes; no extra fee is charged for participation.\" Which is the most accurate Shari'ah assessment?", "options": {"A": "Permissible only if every eligible saver receives an identical fixed gift (no draws or random selection), so that no element of chance or unequal gain remains.", "B": "Impermissible in all cases: any prize linked in any way to bank accounts or cards is prohibited according to AAOIFI's Shari'ah standards.", "C": "Fully permissible: since no explicit entry fee is charged for the draw, and participation is free, the campaign is a standard halal promotion.", "D": "Impermissible: conditioning entry into a random prize draw on maintaining a balance in a qard-based account is tantamount to an impermissible perk by virtue of the loan."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "The prize opportunity is conditional on maintaining a balance in a qard-based current account. A benefit conditioned on a loan is impermissible, even if it is framed as a free promotion.", "topic": "Qard Hasan", "topicUz": "Qarzi hasana", "standard": "SS 19 (Qard)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 47, "question": "Which of the following does not constitute a permissible remedy for a delinquent debtor.", "options": {"A": "Including the name of the delinquent debtor in a list of clients with whom dealings are undesirable (blacklist).", "B": "The penalty clause in supply contracts.", "C": "Stipulation that all deferred installments become immediately due upon delay in payment without an acceptable excuse.", "D": "The penalty clause in murabaha and musawaman contracts."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "A penalty clause that increases the amount payable in Murabaha or Musawamah due to late payment is not a permissible remedy. Other non-interest remedies, such as blacklisting or valid acceleration clauses, may be permissible under their conditions.", "topic": "Debts and default", "topicUz": "Qarz va kechikish", "standard": "SS 3 (Delinquent debtor)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 48, "question": "Which of the following statements is not correct?", "options": {"A": "If the creditor discharges the guarantor, the liability of the debtor is not discharged.", "B": "If the creditor discharges the debtor from the debt, the liability of the guarantor is also discharged.", "C": "If the guarantor settles with the creditor for less than the amount of the debt, he may recover from the principal debtor only the amount he actually paid, not the full guaranteed amount.", "D": "If the guarantor settles the debt with the creditor in a form different from its original kind, he may recover from the principal debtor either the original debt amount or the what he actually paid, whichever is greater."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "The guarantor may not recover more than what is legitimately recoverable from the principal debtor. The statement allowing recovery of whichever is greater is therefore not correct.", "topic": "Kafalah / Guarantee", "topicUz": "Kafolat", "standard": "SS 5 (Guarantees)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 49, "question": "Which of the following is within the authority of the institution as a Mudarib (investment manager)?", "options": {"A": "Mixing unrestricted investment deposits with the institution's funds.", "B": "Mixing restricted investment accounts with the general pool.", "C": "Adhering to the client's consultation in every decision regarding the investment of their funds if such a condition is stipulated.", "D": "Transferring funds from investment deposits to a pool for the benefit of mitigating losses for shareholders in other pools."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "In an unrestricted Mudaraba, the Mudarib has broad authority and may combine unrestricted investment deposits with the institution's funds where permitted. Restricted accounts and transfers for unrelated shareholder benefit are not within that authority.", "topic": "Mudarabah", "topicUz": "Muzoraba", "standard": "SS 13 / SS 40", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 50, "question": "A trading company concluded a purchase contract with a supplier for a specified quantity of wheat. Immediately after the conclusion of the contract, the company received electronic copies of the bill of lading and warehouse receipts, evidencing the identification of the wheat and the location of its storage in another city, and stipulating that delivery of these documents constitutes takhliya (constructive delivery) in favour of the purchaser. It was agreed that the physical delivery of the wheat to the company's premises would take place two weeks after the contract date. Before the scheduled physical delivery, the company wished to sell a portion of that wheat to a distributor located in the same city where the warehouse is situated. What is the Shariah ruling on this transaction?", "options": {"A": "Possession is deemed realised if the contract explicitly stipulates that the electronic documents constitute valid Shariah possession. If such stipulation does not exist, the Shari'ah-recognised possession is not realised, regardless of risk transfer.", "B": "Possession (qabdh) is not deemed to have occurred, as Shariah-recognised possession requires actual ability to take and move the goods.", "C": "Possession is not deemed realised due to the large quantity, long distance, and lack of assumption of risk immediately.", "D": "Constructive possession (qabdh hukmi) is deemed realised upon receiving the documents representing the identified wheat in the warehouse, thereby permitting its disposal through sale."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "Constructive possession may be realised through receipt of documents that represent identified goods and enable disposal. Physical movement to the purchaser's premises is not required before resale where qabdh hukmi has occurred.", "topic": "Possession (Qabd)", "topicUz": "Qabz (egalik)", "standard": "SS 18 (Possession)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 51, "question": "If an agent buys commodities on behalf of a principal in organised markets and then wants to purchase them for himself, what is the essential step to ensure the separation of the agent's risk from the principal's risk?", "options": {"A": "Providing notice by email only", "B": "Having independent offer and acceptance between the principal and the agent", "C": "Obtaining written approval from the institution", "D": "Registering the contract in a Shariah court"}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "A separate offer and acceptance between the principal and the agent is required to transfer the commodity from the principal to the agent and separate the risks of the two capacities.", "topic": "Wakalah", "topicUz": "Vakola", "standard": "SS 23 (Agency)", "difficulty": "Easy", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 52, "question": "The utilization concession contract for exploration of minerals is characterized as a form of.", "options": {"A": "An Ijarah contract for persons.", "B": "An Ijarah contract with a joint worker.", "C": "An Ijarah contract with a private worker.", "D": "Ju'ala contract."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "A mineral exploration concession is closer to Ju'ala, where entitlement is linked to achieving the specified result rather than a standard employment or service Ijarah.", "topic": "Ju'alah", "topicUz": "Ju'ala", "standard": "SS 15 (Ju'alah) / SS 22 (Concessions)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 53, "question": "What action should the Shari'ah Board take if there is a concern that the fatwa may be exploited for illegitimate purposes?", "options": {"A": "Refrain from issuing the fatwa and preserve the inquiry.", "B": "Publish the fatwa without restrictions.", "C": "Ignore the inquiry.", "D": "Issue the fatwa without restrictions."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "Where a fatwa may be abused for illegitimate purposes, the Shari'ah Board should refrain from issuing it and keep the inquiry preserved rather than facilitating misuse.", "topic": "Shariah governance", "topicUz": "Shariat boshqaruvi", "standard": "SS 29 (Fatwa ethics)", "difficulty": "Easy", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 54, "question": "Which of the following options represents a permissible form of tawarruq according to Shariah standards?", "options": {"A": "The client requests liquidity from the institution based on tawarruq; the institution purchases a commodity from the exchange and sells it to the client on a deferred payment basis. The client then appoints the institution as his agent to sell the commodity for cash in the exchange to a party other than the one from whom the institution purchased it.", "B": "The client appoints the institution as an agent to purchase the commodity from the exchange and then to sell it to a third party.", "C": "The client requests liquidity from the institution based on tawarruq; the institution purchases a commodity from the exchange and sells it to the client on a deferred payment basis. The client then requests the institution to arrange, on his behalf, an agency agreement to sell the commodity in the exchange to a party other than the one from whom the institution purchased it.", "D": "The client requests liquidity from the institution based on tawarruq; the institution purchases a commodity from the exchange and sells it to the client on a deferred payment basis. The client then sells the commodity himself, or through his own broker, for cash in the exchange to a party other than the one from whom the institution purchased it."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "Permissible tawarruq requires the client to have genuine ownership and disposal. The client should sell the commodity himself or through his own independent broker, not through the institution that arranged the financing.", "topic": "Tawarruq", "topicUz": "Tavarruq", "standard": "SS 30 (Tawarruq)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 55, "question": "Excessive uncertainty is:", "options": {"A": "What directly affects the contract and may lead to disputes, but not in most cases.", "B": "What dominates the contract until the contract is described by it, and it is likely to lead to disputes.", "C": "What does not affect the contract and does not invalidate it.", "D": "What is not affected by different environments and eras."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "Excessive gharar is uncertainty that dominates the contract and is likely to cause dispute, not a minor or incidental uncertainty.", "topic": "Gharar", "topicUz": "G'arar", "standard": "SS 31 (Gharar)", "difficulty": "Easy", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 56, "question": "The Hamish jiddiya (security deposit) is the amount paid as a confirmation of the binding promise to cover the damages caused by the customer's breach of the contract, and the Zakah payable on this security deposit should be paid by:", "options": {"A": "The party that has received it.", "B": "There is no zakah payable on it.", "C": "The party which has provided it.", "D": "Equally by both the promisor and the IFI."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "The security deposit remains owned by the party that provided it until it is lawfully applied against actual damages. Therefore, zakah remains the responsibility of the provider.", "topic": "Zakah", "topicUz": "Zakot", "standard": "SS 35 (Zakah)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 57, "question": "A client decided not to use the credit facilities granted to them by a financial institution within the specified validity period. What are the rights of the institution according to Shariah standards?", "options": {"A": "The client is not required to compensate the institution if the facilities are not used.", "B": "The institution has the right to impose a fine on the client for non-use, with the fine amount to be donated to charitable causes.", "C": "The institution has the right to cancel the facilities without compensation.", "D": "The client must compensate for the actual damage suffered by the institution."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "If the client does not use the credit facilities within the specified period, the client is not required to compensate the institution merely for non-use.", "topic": "Credit facilities", "topicUz": "Kredit liniyalari", "standard": "", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 58, "question": "Choose which of the following statements is correct:", "options": {"A": "The seller's display of his merchandise on the website constitutes a promise to sell, and clicking the acceptance icon by the purchaser constitutes an offer which requires the acceptance of the seller (the website owner).", "B": "The seller's display of his merchandise on the website constitutes an offer to the public, and clicking the designated key (icon) constitutes acceptance, regardless of whether the website system requires confirmation of acceptance or not.", "C": "There is no correct option.", "D": "The seller's display of his merchandise on the website constitutes an offer to the public, and clicking the designated key (icon) constitutes acceptance, provided that the website system does not require confirmation of acceptance. If confirmation is required, the acceptance is not effected until such confirmation occurs."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "An online display may constitute an offer to the public, and clicking the designated icon can constitute acceptance unless the system requires further confirmation; if confirmation is required, acceptance is complete only after confirmation.", "topic": "Electronic contracts", "topicUz": "Elektron shartnomalar", "standard": "SS 38 (Online dealings)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 59, "question": "During the process of liquidating assets, it was discovered that some debts are uncollectible, and provisions were made for them. How does this affect the distribution of profits?", "options": {"A": "Profits are distributed in full without considering these debts.", "B": "The distribution of profits is postponed until all debts are collected.", "C": "These debts are excluded from the distributable profits, and the remaining profits are distributed.", "D": "Profits are distributed with a proportionate deduction from the capital to cover the uncollectible debts."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "Uncollectible debts are excluded from profits available for distribution. The remaining distributable profits may then be distributed.", "topic": "Mudarabah", "topicUz": "Muzoraba", "standard": "SS 13 / SS 40", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 60, "question": "A person left behind a registered patent in his name upon death. How should this financial right be divided among his heirs?", "options": {"A": "The heirs must retain the patent and benefit from its proceeds according to their respective Shari'ah-recognized shares, without selling it.", "B": "The heirs may sell the patent if there is no Gharar, fraud, or deceit, and if the law does not prohibit it. The proceeds should be divided according to their Shari'ah-recognized shares.", "C": "The patent should be immediately canceled as it expires upon the owner's death and cannot be transferred to the heirs", "D": "There is no correct option."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "Patents and similar intellectual property are recognized financial rights. They may be transferred or sold if the transaction is lawful and free from gharar, fraud and deceit, and the proceeds are distributed according to Shari'ah inheritance shares.", "topic": "Intellectual property", "topicUz": "Intellektual mulk", "standard": "SS 42 (Financial rights)", "difficulty": "Easy", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 61, "question": "After the institution's agent purchases gold on its behalf and takes valid possession, the agent wishes to purchase that gold from the institution on a murabaha basis. This transaction is not permissible.", "options": {"A": "False", "B": "True"}, "type": "tf", "marked": "B", "verified": "B", "explanation": "Gold is a ribawi item. A Murabaha purchase of gold on a deferred basis is not permissible because exchange of gold for money must satisfy spot exchange requirements.", "topic": "Gold and currency exchange", "topicUz": "Oltin va valyuta", "standard": "SS 57 (Gold)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 62, "question": "A well-known retail chain has issued a loyalty program card that entitles the cardholder to obtain discounts and proportional rebates on purchases made from its stores. The card does not entitle the holder to any services other than discounts, and requires an initial enrolment fee without any subsequent monthly subscription. The issuance of this card and subscription thereto is Shari'ah-compliant.", "options": {"A": "False", "B": "True"}, "type": "tf", "marked": "B", "verified": "B", "explanation": "Membership and card-related fees may be permissible, and non-prohibited privileges such as discounts and rebates may be granted, provided the structure does not involve interest or prohibited benefits.", "topic": "Digital finance / fintech", "topicUz": "Raqamli moliya", "standard": "SS 2 (Cards)", "difficulty": "Medium", "status": "review", "reviewNote": "Ro'yxatga olish to'lovi evaziga chegirma karta (loyalty card) ruxsati bo'yicha AAOIFI pozitsiyasini tekshiring.", "source": "file"}, {"id": 63, "question": "A platform company enters into employment arrangements with experts whose services will benefit several Islamic banks participating in the platform. The required work is specified, such as API development, electronic maintenance and technical fault handling. Separate working hours are not allocated to each bank; instead, the company allocates the experts' efforts according to actual business needs. The experts receive fixed monthly salaries from the company, while the banks pay monthly platform subscription fees covering the cost of these employees and other technical infrastructure services. The contract also allows the company to outsource part of the experts' work to freelancers during workload peaks, without seeking the banks' permission each time, while maintaining the agreed service level. As Shari'ah adviser to one of the participating banks, how should the validity of these arrangements be assessed?", "options": {"A": "The arrangement is not Shariah-compliant, because hiring a person for the benefit of multiple parties without allocating specific working hours and a separate wage for each party constitutes excessive uncertainty, and the Standard only permits such hiring if each beneficiary's share of the wage is precisely determined.", "B": "The arrangement is impermissible, because the company does not \"own\" the service at the time of contracting if it intends to outsource part of the work to freelancers, and hiring of persons cannot be concluded on future work that may be executed by third parties.", "C": "The contract is valid only between the experts and the company, but the relationship between the bank and the platform is tantamount to an embedded loan, since the subscription fee covers the cost of unnamed persons, making the bank's payment a financing to the company rather than a wage for a defined service.", "D": "The arrangement is generally permissible, since the Standard on Hiring of Persons allows a shared employee between multiple employers as long as the nature, type, and specifications of the work are sufficiently defined to remove ambiguity, even if working hours are not allocated per bank, and it is also permissible for the primary employer to have the work performed through others."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "A shared employee arrangement is acceptable when the nature, type and specifications of the work are sufficiently defined. Outsourcing can also be allowed where the contracted service is defined and the provider remains responsible for performance.", "topic": "Hiring of persons", "topicUz": "Shaxslarni yollash", "standard": "SS 34 (Hiring of persons)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 64, "question": "An Islamic bank holds a portfolio of long-term Murabaha and Istisna financing receivables, fixed assets (buildings, equipment), and substantial cash balances with other Islamic banks. When computing its Zakah base in line with AAOIFI Shariah Standard No. (35), which statement most accurately reflects what should be included in, and excluded from, the Zakah base?", "options": {"A": "The bank itself is not subject to Zakah; only account holders are, so no separate Zakah base is prepared for the bank.", "B": "All financing receivables are excluded from the Zakah base and only cash is subject to Zakah.", "C": "All assets, including buildings and equipment, must be included in the Zakah base simply because they are owned by the bank.", "D": "Zakatable assets include collectible financing receivables, cash and cash equivalents, and trading inventory, while fixed assets held for use (not for sale) are excluded from the Zakah base."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "The Zakah base includes zakatable assets such as cash, cash equivalents, collectible receivables and trading assets. Fixed assets held for use are generally excluded.", "topic": "Zakah", "topicUz": "Zakot", "standard": "SS 35 (Zakah)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 65, "question": "An Islamic digital investment platform offers a pooled Mudaraba investment account. Disclosure says: actual profit is shared 40% to the institution and 60% to investors. If annual return exceeds 10%, the institution takes 20% of the profit above 10% as a performance fee; the rest of that excess is still shared 40% : 60%. No capital or minimum return is guaranteed. According to Shariah Standard No. 40, what is the ruling on this performance fee feature?", "options": {"A": "Impermissible, because it fixes a lump sum of profit for the institution.", "B": "Permissible, because it gives the institution an additional ratio based share of excess profit, while all distributions remain ratio based.", "C": "Impermissible, because it implies guaranteeing a certain return to investors.", "D": "Impermissible, because it ties profit to an external price index."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "The performance feature is based on a ratio of actual profit, not a lump sum or capital guarantee. Profit-sharing ratios may be structured by agreed profit tiers if they remain ratio-based.", "topic": "Mudarabah", "topicUz": "Muzoraba", "standard": "SS 13 / SS 40", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 66, "question": "On an Islamic fintech auction platform, a seller secretly arranges with a friend to place fake bids without intending to buy, only to push the price higher for other bidders. After winning, the buyer discovers this arrangement. Which type of option does he have under Shariah?", "options": {"A": "Option upon misrepresentation by word.", "B": "Option upon concealment of defect.", "C": "Option of stipulation.", "D": "Option upon fraud."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "Fake bidding to inflate the price is fraudulent conduct. The buyer therefore has the option arising from fraud.", "topic": "Khiyar", "topicUz": "Xiyor", "standard": "AAOIFI Khiyar standards", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 67, "question": "A wholesale trader signs a spot sale contract for a quantity of steel with a supplier, pays the full price immediately, and stipulates for himself in the contract \"an option to cancel for three days from the date of delivery\" to check quality at his warehouse. Two days later, steel prices in the market drop sharply and he is satisfied with the quality. Does he still have the Shari'ah right to rescind by virtue of khiyar al shart?", "options": {"A": "Yes, he may rescind within the stipulated period even if his reason is price change rather than defect.", "B": "The option of stipulation is nullified by payment of the full price.", "C": "The option of stipulation lapses once the goods leave the supplier's warehouse.", "D": "No, the option of stipulation only exists if he finds a defect in the steel."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "A valid stipulated option allows rescission within the agreed period. It is not limited to cases of defect unless the contract makes it so.", "topic": "Khiyar", "topicUz": "Xiyor", "standard": "AAOIFI Khiyar standards", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 68, "question": "An Islamic bank launches a digital treasury platform for liquidity management among Islamic banks, offering intraday and short-term repurchase (repo) arrangements over Shariah-compliant sovereign sukuk. In one deal, Bank A sells a share of its Ijarah sukuk portfolio to Bank B at the current market price for cash, alongside a binding side agreement that Bank A will repurchase the same sukuk from Bank B after 7 days at a higher pre-agreed price, regardless of the market price at that time. Which is the more accurate Shari'ah characterisation of this transaction?", "options": {"A": "Not permissible, because it effectively constitutes an interest-bearing loan structured as a sale with a binding commitment to repurchase at a higher price.", "B": "Permissible, because these are simply two independent sales contracts, and their being linked by a side agreement does not affect their validity."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "A sale linked to a binding repurchase at a higher price functions as a disguised interest-bearing financing arrangement, not an independent sale.", "topic": "Sukuk", "topicUz": "Sukuk", "standard": "SS 58 (Repurchase) / SS 17", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 69, "question": "In syndicated financing, it is not permissible:", "options": {"A": "There is no correct option", "B": "to guarantee capital in case of misconduct, negligence or breach of conditions.", "C": "for any of the participating institutions to receive all its profits and entitlements in a currency other than the currency of the syndication according to the prevailing exchange rate on the day of receiving such amounts.", "D": "for the investment agent or any other party of the Musharaka or the Mudaraba to provide a commitment to safeguard any other party against exchange rate fluctuations."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "In syndicated financing, parties may settle profits in another currency at the prevailing exchange rate, and guarantees for misconduct or negligence are recognized. However, a commitment by the investment agent or another party to protect others from exchange-rate fluctuations is not permissible.", "topic": "Syndicated financing", "topicUz": "Sindikatlashgan moliya", "standard": "SS 24 (Syndicated financing)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 70, "question": "When the client signs the master agreement, the bilateral promise is:", "options": {"A": "Not binding on both parties, but when both parties enter into a contract pursuant to the framework, that contract is subject to all the terms and conditions agreed upon in the general framework.", "B": "Not binding on both parties, merely serving as an explanatory memorandum of the terms used in the related contracts.", "C": "Binding on the party benefiting from the required financing.", "D": "Binding on both parties, obligating them to engage in transactions because of it."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "The master agreement/general framework does not by itself bind both parties to enter transactions. Once a specific contract is concluded under the framework, that contract is governed by the agreed framework terms.", "topic": "Contracts (general)", "topicUz": "Shartnomalar (umumiy)", "standard": "SS 49 (Wa'd)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 71, "question": "A conventional multilateral development bank submitted a request for syndicated financing to cover infrastructure needs in its member states. Several Islamic financial institutions responded to this request by proposing a syndicated financing structure using commodity murabaha (tawarruq). In light of the Accounting and Auditing Organization for Islamic Financial Institutions (AAOIFI) Shariah Standards, what are the key controls that ensure this transaction's compliance with the standards?\n\n1. The syndicated financing arrangement must be structured, executed, and monitored under the supervision of the Shariah Supervisory Boards (SSBs) of the participating institutions, with reference given to forming a joint Shariah committee whose decisions are binding on all participating parties.\n2. A resolution must be issued by the SSBs or the joint Shariah committee confirming the existence of a genuine need for financing via tawarruq, along with a declaration that other Shariah-compliant financing modes better aligned with Maqasid al-Shariah are insufficient to meet this need, noting that tawarruq is not a primary financing or investment mode.\n3. The development bank must take actual or constructive possession of the commodity subject to the tawarruq transaction in a manner that enables it to genuinely hold and dispose of it without impediment.\n4. The development bank must sell the purchased commodity to a third party independent from the group of Islamic financial institutions from which it purchased the commodity on a deferred basis, in order to avoid the prohibited inah sale, ensuring that the commodity does not revert to its original seller by prior agreement or customary practice.\n5. The development bank shall not appoint the group of Islamic financial institutions, or their agent, to sell the commodity it purchased from them; likewise, these institutions may not sell the commodity on behalf of the client, except where the law mandates otherwise.\n6. The group of Islamic financial institutions shall not arrange for a third party, acting under their agency, to sell the commodity to the development bank.\n7. The development bank must sell the commodity itself or through an independent agent, provided such agent is not part of the selling group of Islamic financial institutions.\n\nSelect the correct answer from the following:", "options": {"A": "2, 4, 5, 6, and 7 only.", "B": "1, 2, 3, 5, and 7 only.", "C": "2, 3, 4, 5, 6, and 7 only.", "D": "All the controls listed above."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "For organised tawarruq in syndicated financing, all listed controls are relevant: Shariah supervision, genuine need, possession, independent onward sale, and avoiding agency arrangements that cause the commodity to return to the original seller or make the seller sell on behalf of the client.", "topic": "Tawarruq", "topicUz": "Tavarruq", "standard": "SS 30 / SS 24", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 72, "question": "A Gulf-based Islamic investment bank is advising a non-Muslim sovereign wealth fund (SWF) that wants to hedge equity and commodity price risk using Shariah-compliant structures. The SWF is considering the following three proposals for its Shariah-compliant window:\n\na) Single-stock \"call option\" via urbun and khiyar\n\nFor a listed Shariah-compliant equity, instead of a listed call option, the bank structures a spot share sale with urbun (down-payment): the SWF pays 5% of the share price upfront as urbun, with the right, for three months, either to complete the purchase at a fixed price or to walk away, in which case the bank keeps the urbun.\n\nThis is booked as a sale with urbun and khiyar (option of stipulation) under Shariah, not as a freestanding option contract.\n\nb) Index option exposure via promise-based strategy\n\nFor a Shariah-screened equity index, the bank proposes a strategy under which:\n\nThe SWF signs a unilateral, binding promise to buy a pre-identified basket of index constituents from the bank at a specified strike price on a future date if the index falls below a trigger level.\n\nThe bank, on its side, gives a non-binding undertaking that it will sell the basket if the SWF exercises its right.\n\nNo separate \"option fee\" is charged; instead, the bank embeds its expected cost into wider bid-offer spreads when it transacts spot and murabahah for the basket.\n\nc) Commodity swap-like hedge using parallel murabahah\n\nTo hedge 12-month exposure to a Shariah-compliant commodity index, the bank arranges a rolling series of back-to-back murabahah trades:\n\nEach month, the SWF purchases a Shariah-compliant commodity from the bank on deferred payment (cost plus markup) and simultaneously appoints the bank as agent to sell the commodity spot to a third party. The bank uses the liquidity to take its dues as per the stipulation of the contract.\n\nThe bank simultaneously enters, for its own book, mirror murabahah transactions in the opposite direction to offset its price risk.\n\nThe bank markets this to the SWF as \"an Islamic commodity swap alternative\" with economically similar pay-offs to a fixed-for-floating commodity swap, but without any stand-alone swap contract.\n\nWhich of the following assessments is most consistent with AAOIFI's Shari'ah standards?", "options": {"A": "Only Proposal 2 is Shariah-compliant, because Standards 20 and 21 prohibit urbun, khiyar-based and murabahah-based structures that result in contingent payoffs, but allow wa'd-based hedging structures even if they are functionally equivalent to conventional options and swaps.", "B": "The urbun-based single-stock structure in Proposal 1 and the wa'd-based index structure in Proposal 2 can, in principle, be Shari'ah-compliant if properly documented as a sale with urbun/khiyar and a unilateral promise strategy respectively (with no trading of the right or separate option premium), but Proposal 3 may be problematic because the rolling commodity murabahahs may not fully fulfill the requirements of the Shari'ah standards.", "C": "Proposals 1 and 3 are broadly acceptable as long as each transaction is a genuine, separable sale or murabahah with proper possession and transfer of risk, and as long as there is no freestanding, tradable options or swaps contract; Proposal 2, however, is problematic if the unilateral promise becomes practically two-sided or if an explicit option fee is charged, because that would create a de facto equity index option, which Standards 20 and 21 prohibit.", "D": "All three structures are impermissible because they replicate the economic effect of options and swaps, and Standards 20, 21, and 42 prohibit any arrangement whose economic outcome resembles that of conventional derivatives, regardless of the underlying contracts used."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "The selected assessment treats the proposed structures as impermissible where their substance and economic outcome replicate conventional derivative options or swaps, notwithstanding the use of sale, promise or murabahah labels.", "topic": "Hedging / derivatives", "topicUz": "Xejirlash", "standard": "SS 20 / SS 21 / SS 45", "difficulty": "Hard", "status": "review", "reviewNote": "Urbun va va'dga asoslangan tuzilmalar (B varianti) ayrim shartlarda joiz bo'lishi mumkin — D bilan solishtirib tekshiring.", "source": "file"}, {"id": 73, "question": "An Islamic bank uses a digital platform to finance a buy to let investment apartment for a small real estate company through Murabahah, with the apartment pledged as collateral. The collateral agreement states that the client grants the bank an irrevocable agency: if the client defaults on three instalments, the bank may manage leasing of the pledged apartment to third parties at ujrat al mithl via the platform, allocate all net rental income to settle overdue and current instalments until the debt is fully repaid all without going to court. Which is the most accurate ruling on this clause?", "options": {"A": "Impermissible, because the relevant Shariah standard limits the murtahin's agency to sale for debt recovery and does not extend it to leasing, even for collection purposes.", "B": "Permissible if leasing is at ujrat al mithl or more, the bank acts as the client's agent, only the debt amount is taken from rent, and any surplus is returned to the client, as this is a pre agreed enforcement agency over the collateral upon default.", "C": "Impermissible, because the bank may only enforce on the collateral through court ordered sale, not by managing and leasing it.", "D": "Permissible in all cases, even if the bank keeps rental income beyond the amount of the debt."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "The clause is acceptable where the bank acts only as the client's agent, leases at a fair market rent, applies only the amount due to the debt, and returns any surplus to the client.", "topic": "Rahn / Pledge", "topicUz": "Rahn (garov)", "standard": "SS 39 (Rahn)", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 74, "question": "If an Islamic insurance company is liquidated, all provisions and accumulated reserves related to insurance:", "options": {"A": "Should be spent on charitable purposes.", "B": "Are the entitlement of the insurance company shareholders.", "C": "Should be divided equally among the company's shareholders and policyholders.", "D": "Are the entitlement of policyholders."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "In a takaful/Islamic insurance structure, provisions and accumulated reserves related to the insurance fund belong to the policyholders/participants rather than the shareholders.", "topic": "Takaful", "topicUz": "Takoful", "standard": "SS 26 (Islamic Insurance)", "difficulty": "Easy", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 75, "question": "A major airline approaches an Islamic bank to hedge against rising jet fuel prices over the next year. The bank proposes three structures:\n\n1. Buying exchange traded call options on jet fuel on a major commodity exchange, paying a standalone option premium, with these options actively traded in the market.\n2. Concluding a spot sale of specified jet fuel in identified tanks, where the airline pays an Urbun (earnest money) now; it has the right, for one month, either to complete the purchase at the agreed price or walk away, in which case the seller keeps the Urbun. This right is not tradable in any secondary market.\n3. Issuing \"digital option tokens\" representing the right to buy a set quantity of jet fuel at a fixed strike price; these tokens are freely traded on a secondary platform and their prices fluctuate with the market.\n\nAccording to AAOIFI Shariah Standard No. 20 \"Commodities Sale in Organised Markets\", which statement is most accurate?", "options": {"A": "Structure (2) is impermissible because Urbun resembles gambling on the deposit, whereas (1) and (3) are permissible if used purely for hedging.", "B": "Only (1) and (3) are permissible, because they trade on organized markets and give liquidity to exit positions.", "C": "Structures (1) and (3) are impermissible, as SS 20 prohibits forming and trading commodity options, while (2) is permissible as a form of Urbun sale with stipulated option explicitly cited as a Shariah compliant alternative to conventional options, on condition that the option right itself is not traded independently.", "D": "All three structures are permissible since they all serve a hedging purpose and physical delivery is not essential."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "SS 20 does not permit creating or trading commodity options as independent rights, even for hedging. A non-tradable urbun sale with a stipulated option can be used as a Shariah-compliant alternative if the option right itself is not separately traded.", "topic": "Hedging / derivatives", "topicUz": "Xejirlash", "standard": "SS 20 / SS 53", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 76, "question": "It is permitted to stipulate a penalty clause in:", "options": {"A": "Murabahah contract.", "B": "All of the options are correct.", "C": "Istisna'a contract.", "D": "Salam contract."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "A penalty clause may be stipulated in Istisna'a because it relates to delay or non-performance in manufacturing/construction obligations, unlike penalty on monetary debts in Murabahah or Salam.", "topic": "Istisna", "topicUz": "Istisno", "standard": "SS 11 (Istisna) / SS 3", "difficulty": "Easy", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 77, "question": "Hamed seeks to monetize his commercial papers and approaches Bank ABC, where he maintains an account. What is the Shariah-compliant course of action in this case?", "options": {"A": "Hamed appoints the bank to collect the proceeds of the commercial papers upon maturity for a known fee, on the condition that the bank grants him a Qard Hasan equivalent to the value of the commercial papers after deducting the fee, and without a promise to offset the loan against his account balance.", "B": "Hamed appoints the bank to collect the proceeds of the commercial papers upon maturity and credit them to his account for a known fee. In a separate contract, the bank grants Hamed a Qard Hasan (interest-free loan) equivalent to the value of the commercial papers after deducting the fee, with a bilateral promise to offset the loan against his account balance.", "C": "Hamed obtains a loan from the bank equivalent to the value of the commercial papers, with the condition that he appoints the bank to collect the proceeds upon maturity for a known fee, and without a promise to offset the loan against his account balance.", "D": "There is no correct option."}, "type": "mcq", "marked": "B", "verified": "B", "explanation": "The selected structure separates the collection agency for a known fee from the Qard Hasan and uses an agreed set-off mechanism when the commercial paper proceeds are credited, avoiding discounting the commercial papers as a debt sale.", "topic": "Commercial papers", "topicUz": "Tijorat qog'ozlari", "standard": "SS 16 (Commercial papers)", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 78, "question": "The institution authorized the client to purchase a vehicle for the purpose of leasing it to the client through Ijarah Muntahia Bittamleek (lease ending with ownership). The institution obtained a binding undertaking from the client to lease the vehicle if the institution leased it to him; however, the institution itself did not undertake to lease it. This arrangement was carried out in accordance with the institution’s policies. No fee was charged for this agency. Wishing to ascertain the client’s credit position, the institution stipulated for itself an option to revoke the agency within three days. On the second day, the client purchased the required vehicle and notified the institution of the purchase. The institution then rejected the vehicle, stating that it was exercising its right to revoke the agency within the stipulated period, and that the vehicle is not accepted by the institution and the client may dispose of it as he wishes. In this case study:", "options": {"A": "The institution is entitled to reject the vehicle because it stipulated an option to revoke the agency as part of the financing process. The agency within the financing arrangement is binding, and the option of stipulation is valid in binding financial contracts.", "B": "The institution is entitled to reject the vehicle because it stipulated an option to revoke (khiyar al-shart). An agency contract without a fee is non-binding, but upon purchase by the agent, it becomes binding, and the option of stipulation is valid in binding financial contracts.", "C": "The institution is not entitled to reject the vehicle because the client purchased it for the institution before the institution exercised its right to revoke the agency.", "D": "The institution is not entitled to reject the vehicle because the option to revoke is not valid in a non-binding agency contract."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "The selected answer treats the agency as part of a binding financing arrangement and gives effect to the stipulated option to revoke within the agreed period.", "topic": "Wakalah", "topicUz": "Vakola", "standard": "SS 23 (Agency) / SS 9 (IMB)", "difficulty": "Hard", "status": "review", "reviewNote": "Vakolatni bekor qilish xiyori va majburiy moliyalashtirish jarayoni talqinini (A vs C) tekshiring.", "source": "file"}, {"id": 79, "question": "A GCC Islamic asset manager is launching a Shariah-compliant global equity fund that tracks a custom index of “green infrastructure” companies. One of the largest potential constituents is “Global InfraCo PLC”, a listed multinational whose main business is building and operating toll roads and renewable energy assets. The manager’s Shari’ah team prepares the following summary based on Global InfraCo’s latest audited financials and notes, applying AAOIFI Shariah Standard No. 21 (Securities, Shares and Bonds):\n\n1. The company’s core business (infrastructure development, toll operations, and renewables) is in principle permissible under Shari’ah.\n2. The memorandum and articles of association include a broad objects clause authorising the company, inter alia, “to borrow, lend, invest and deal with all kinds of financial instruments and securities, including interest-bearing instruments, as the board may determine,” but the company’s stated primary purpose is infrastructure development.\n3. On the balance sheet date, based on market capitalisation (Market Cap):\n   a) Total interest-bearing debt = 28% of Market Cap.\n   b) Total interest-bearing deposits and cash in conventional accounts = 12% of Market Cap.\n4. In the income statement for the year, interest income and other prohibited revenue, mainly from cash deposits and a small legacy bond portfolio, equal 4.3% of total revenue; these prohibited revenues are disclosed as “other income” and are clearly separable.\n5. The company’s Shari’ah screening provider confirms that the above percentages are calculated correctly and that no other significant haram streams are identified.\n6. The portfolio manager argues that Global InfraCo should pass AAOIFI’s mixed-activity tests because the principal activity is permissible, interest-bearing debt and deposits both remain below 30% of Market Cap, and total prohibited income is below 5% of total revenue. Therefore, the fund can invest in the shares and ignore the small haram component because it is “immaterial” in absolute size.\n\nWhich of the following is the most accurate Shari’ah assessment?", "options": {"A": "Even if Global InfraCo satisfies the 30% and 5% quantitative thresholds, the fund must not invest because Standard 21 requires that companies with any non-trivial interest-bearing loans or deposits be treated as fully non-compliant; the dispensation with ratios and purification is limited to unlisted private companies, not to listed joint-stock companies.", "B": "Global InfraCo passes the AAOIFI screening; its core activity is permissible; interest-bearing debt (28%) and deposits (12%) are each below the 30% of Market Cap ceiling; and total prohibited income (4.3%) is within 5%, which is tolerable as de minimis; therefore, the fund may invest and there is no need to purify any part of the returns.", "C": "Global InfraCo’s shares may be invested in and traded only if: (i) the company’s articles do not list interest-based dealings as one of the purposes of incorporation; and (ii) both interest-bearing debt and deposits plus total prohibited income remain below AAOIFI’s percentage thresholds (30% for debt, 30% for deposits, 5% for prohibited income), with the fund then required to calculate and dispose of its share of the prohibited income to charitable causes at the end of each financial period.", "D": "Global InfraCo is completely impermissible for investment because any explicit permission in the articles to deal in interest-based instruments automatically disqualifies the company, regardless of actual levels of interest-bearing debt, deposits, or prohibited income."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "AAOIFI screening is not limited to numerical ratios only. The company must satisfy the qualitative/objectives test, remain within the debt, deposit and prohibited income thresholds, and any prohibited income share must be purified rather than ignored.", "topic": "Shares and investment", "topicUz": "Aksiyalar va investitsiya", "standard": "SS 21 (Financial papers)", "difficulty": "Hard", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 80, "question": "A Gulf Islamic bank engages an external debt recovery firm on a Ju’alah basis to collect overdue SME financing: “Recover the full outstanding amount within 90 days — earn 15% of whatever you collect.” The agent recovers 60% of the debt within 90 days but cannot recover the rest. The bank refuses any payment, insisting the Ju’alah reward is due only on full recovery. Under AAOIFI Shariah Standard No. 15 (Ju’alah), which is most accurate?", "options": {"A": "The bank is correct on the Ju’alah ruling — no reward is due for partial completion — but since the bank benefited from the partial recovery, the agent may claim a standard wage (ujrat al-mithl) for the actual services rendered.", "B": "The bank is correct: since full recovery was stipulated as the result, no reward is due for partial collection.", "C": "The agent is automatically entitled to a proportionate share of the 15% fee, because partial effort cannot go uncompensated under any circumstance in Shari’ah.", "D": "The contract is void from the outset because Ju’alah for debt collection requires a fixed lump-sum reward, not a percentage of recovered amounts."}, "type": "mcq", "marked": "A", "verified": "A", "explanation": "In Ju’alah, the stipulated reward is linked to achieving the specified result. If the result is not fully achieved, the agreed reward is not due; however, where the principal benefits from partial work, a fair wage for actual benefit may be claimed.", "topic": "Ju'alah", "topicUz": "Ju'ala", "standard": "SS 15 (Ju'alah)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 81, "question": "Which of the following applications is considered a legitimate application of Shirkah al-Wujooh?", "options": {"A": "Based on their creditworthiness, Zaid and Amr entered into a partnership where they established “ZA Debt Collection,” agreeing with their clients that the company would be entitled to a percentage of the collected debts as a fee.", "B": "Based on their creditworthiness, Zaid and Amr entered into a partnership where they established “ZA Transport,” with Zaid contributing buses as his share of the capital, while Amr managed the company without contributing capital.", "C": "There is no correct option.", "D": "Based on their creditworthiness, Zaid and Amr entered into a partnership where they established “ZA Trading,” agreeing that neither would contribute cash capital, but they would purchase goods on credit, with Zaid guaranteeing 40% of the price and stipulating 60% of the profits for himself."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "Shirkah al-Wujooh is based on the partners’ creditworthiness, where partners purchase goods on credit and trade without contributing cash capital at the outset. The trading arrangement in option D best matches that structure.", "topic": "Musharakah", "topicUz": "Mushoraka", "standard": "SS 12 (Sharika)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 82, "question": "Which of the following constitutes an impermissible use of indices?", "options": {"A": "Linking an investment manager's incentive to the fund achieving a return exceeding a certain level of a specified index.", "B": "Mandating a broker, by the Islamic Financial Institution (IFI), to sell a commodity in organized markets when a certain index reaches a specified point.", "C": "Linking the amount of the donation commitment to a charitable entity, in case of late payment, to a particular index.", "D": "Making the execution of a commodity sale contract by the broker contingent upon a certain index reaching a specified level."}, "type": "mcq", "marked": "D", "verified": "D", "explanation": "A benchmark index may be used as a reference for incentives or instructions in permissible contexts. However, making the execution of the commodity sale contract itself contingent on an index reaching a level creates an impermissible contingent sale arrangement.", "topic": "Indices", "topicUz": "Indekslar", "standard": "SS 27 (Indices)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 83, "question": "Which of the following is not considered among the effects of bankruptcy (taflis):", "options": {"A": "The ineffectiveness of his subsequent transactions, such as sale, gift, or endowment, except for transactions connected to prior dealings, such as rescission for defect or stipulated option to cancel. The ineffectiveness referred to above also applies to the period of uncertainty preceding the declaration of bankruptcy, as determined by the competent authority.", "B": "The non-effectiveness of the bankrupt's acknowledgment, after the declaration of bankruptcy, regarding any of his assets subject to the interdiction, whether such acknowledgment relates to a debt that existed before or after the declaration, unless the creditors confirm that the debt existed prior to the bankruptcy.", "C": "The transfer of ownership of the bankrupt's assets to the creditors in proportion to their debts.", "D": "The attachment of creditors' claims to the assets existing in the debtor's possession at the time of interdiction, as well as to any property that accrues to him without his own transaction, such as gifts."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "Bankruptcy/interdiction restricts the debtor and attaches creditors’ claims to the relevant assets, but it does not automatically transfer ownership of the bankrupt’s assets to creditors. Distribution occurs through liquidation or settlement procedures.", "topic": "Insolvency", "topicUz": "To'lovga qobiliyatsizlik", "standard": "SS 43 (Insolvency)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 84, "question": "If the investment results in profit or capital gain in case of a breach that is advantageous to the principal, then such profit or capital increase:", "options": {"A": "is to the principal only, and the agent is not entitled to the incentive, if any.", "B": "to the agent only, because it is not one of the conditions of agency.", "C": "belongs to the principal without affecting the agent's right to the performance incentive, if any.", "D": "shall be divided equally between them."}, "type": "mcq", "marked": "C", "verified": "C", "explanation": "The agent acts for the principal, so any profit or capital gain generated for the principal remains the principal's property. This does not remove the agent’s right to any agreed performance incentive if its conditions are met.", "topic": "Wakalah", "topicUz": "Vakola", "standard": "SS 46 (Investment Wakala)", "difficulty": "Medium", "status": "verified", "reviewNote": "", "source": "file"}, {"id": 85, "question": "An Islamic bank exchanges US dollars for euros on behalf of a customer (a Sarf transaction). Which condition is essential for the validity of this currency exchange?", "options": {"A": "Both countervalues must be taken into possession, actually or constructively, before the two parties separate.", "B": "Possession may be deferred for up to two business days if this is documented in the contract.", "C": "Spot possession is required only when exchanging two amounts of the same currency.", "D": "A forward exchange rate may be fixed today for settlement next month, provided it is disclosed."}, "type": "mcq", "marked": null, "verified": "A", "explanation": "Currency exchange (Sarf) requires spot mutual possession of both countervalues in the contract session. Deferring either countervalue renders the exchange impermissible.", "topic": "Gold and currency exchange", "topicUz": "Oltin va valyuta", "standard": "SS 1 (Trading in currencies)", "difficulty": "Easy", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}, {"id": 86, "question": "A debtor transfers his creditor to a solvent third party through a valid Hawala (transfer of debt), and the creditor accepts. What is the primary legal effect?", "options": {"A": "The original debtor remains jointly liable together with the transferee until full settlement.", "B": "The original debtor is discharged, and the creditor's claim attaches to the transferee.", "C": "The debt is extinguished entirely and the creditor loses recourse against everyone.", "D": "The creditor may claim from either party at any time, at his absolute discretion."}, "type": "mcq", "marked": null, "verified": "B", "explanation": "In an unrestricted valid Hawala accepted by the creditor, the transferor is discharged and the claim moves to the transferee, unless insolvency of the transferee at the time of transfer was concealed.", "topic": "Hawala", "topicUz": "Havola", "standard": "SS 7 (Hawala)", "difficulty": "Medium", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}, {"id": 87, "question": "In a Sharikat al-'Inan (Musharakah), the partners wish to agree that one partner will bear 70% of any loss although he contributed only 40% of the capital. What is the ruling?", "options": {"A": "Permissible, because partners may freely agree on any loss ratio.", "B": "Permissible only if the partner bearing more loss also receives more profit.", "C": "Not permissible; losses must be borne strictly in proportion to each partner's share in the capital.", "D": "Permissible if approved by the Shariah supervisory board."}, "type": "mcq", "marked": null, "verified": "C", "explanation": "Profit ratios in Musharakah may differ from capital ratios by agreement, but losses must always follow the capital contribution ratio. Any contrary stipulation is void.", "topic": "Musharakah", "topicUz": "Mushoraka", "standard": "SS 12 (Sharika)", "difficulty": "Easy", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}, {"id": 88, "question": "In an Ijarah contract, who bears the cost of major (basic/structural) maintenance of the leased asset, without which the asset cannot provide the intended benefit?", "options": {"A": "The lessee, because he uses the asset.", "B": "The lessor, as owner of the asset; operational/routine maintenance may be placed on the lessee.", "C": "Both parties equally in all cases.", "D": "Whichever party the lessor designates unilaterally after the contract."}, "type": "mcq", "marked": null, "verified": "B", "explanation": "Ownership risk stays with the lessor: major maintenance and structural repairs are the lessor's responsibility, while ordinary operational maintenance may be assigned to the lessee.", "topic": "Ijarah", "topicUz": "Ijara", "standard": "SS 9 (Ijarah)", "difficulty": "Easy", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}, {"id": 89, "question": "An Islamic bank enters a Salam to buy wheat from a farmer and simultaneously enters a Parallel Salam to sell the same specification of wheat to a flour mill. Which condition is required?", "options": {"A": "The two Salam contracts must be legally linked so that default in one excuses performance in the other.", "B": "The two contracts must remain fully independent; the bank's obligation in each stands regardless of performance in the other.", "C": "Parallel Salam is prohibited in all cases.", "D": "The Parallel Salam is valid only if the mill pays its price on the delivery date rather than in advance."}, "type": "mcq", "marked": null, "verified": "B", "explanation": "Parallel Salam is permissible only if the two contracts are independent. Obligations cannot be made contingent on the other contract, and the Salam capital in each must be paid at its own session.", "topic": "Salam", "topicUz": "Salam", "standard": "SS 10 (Salam and Parallel Salam)", "difficulty": "Medium", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}, {"id": 90, "question": "Which of the following distinguishes Istisna' from Salam with respect to the price?", "options": {"A": "The Istisna' price must be paid in full at the contract session, exactly like Salam capital.", "B": "The Istisna' price may be deferred or paid in instalments, unlike the Salam capital which must be paid at the session.", "C": "The Istisna' price may only be paid after delivery of the manufactured item.", "D": "There is no difference between them regarding payment of the price."}, "type": "mcq", "marked": null, "verified": "B", "explanation": "A key flexibility of Istisna' is that the price need not be paid at the session; it may be deferred or paid in instalments linked to stages, whereas Salam requires the capital at the contract session.", "topic": "Istisna", "topicUz": "Istisno", "standard": "SS 11 (Istisna)", "difficulty": "Easy", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}, {"id": 91, "question": "A Mudarabah investment ends with a financial loss. There is no evidence of misconduct, negligence, or breach of terms by the Mudarib. How is the loss borne?", "options": {"A": "Shared between the capital provider and the Mudarib according to the agreed profit ratio.", "B": "Borne entirely by the Mudarib as manager of the funds.", "C": "Borne entirely by the capital provider (Rabb al-Mal); the Mudarib loses only his effort.", "D": "Carried forward as a debt owed by the Mudarib to the capital provider."}, "type": "mcq", "marked": null, "verified": "C", "explanation": "In Mudarabah, financial loss falls on the capital provider alone, while the Mudarib loses the value of his work — unless the loss results from the Mudarib's misconduct, negligence, or breach of conditions.", "topic": "Mudarabah", "topicUz": "Muzoraba", "standard": "SS 13 (Mudaraba)", "difficulty": "Easy", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}, {"id": 92, "question": "Which of the following Sukuk may NOT be traded at negotiated market prices before the underlying assets convert into tangible assets or usufructs?", "options": {"A": "Ijarah Sukuk representing ownership of leased real estate.", "B": "Musharakah Sukuk representing co-ownership of an operating tangible-asset pool.", "C": "Salam Sukuk, whose underlying is a commodity debt owed to the Sukuk holders.", "D": "Sukuk representing ownership of usufructs of identified assets."}, "type": "mcq", "marked": null, "verified": "C", "explanation": "Salam Sukuk represent a monetary/commodity debt claim, so trading them at other than face value amounts to trading in debt. Ijarah and equity-type Sukuk over tangible assets/usufructs are tradable.", "topic": "Sukuk", "topicUz": "Sukuk", "standard": "SS 17 (Investment Sukuk)", "difficulty": "Medium", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}, {"id": 93, "question": "At year-end, a Takaful operator managing the participants' risk fund on a Wakalah basis reports an underwriting surplus. To whom does this surplus belong?", "options": {"A": "To the shareholders of the Takaful operator, as reward for good management.", "B": "To the participants' risk fund; the operator has no right to a share of the underwriting surplus itself.", "C": "Equally to shareholders and participants.", "D": "To the regulator, to be spent on charitable purposes."}, "type": "mcq", "marked": null, "verified": "B", "explanation": "Underwriting surplus belongs to the participants' fund. The operator earns its Wakalah fee (and any Mudarib share of investment profit if agreed) but may not appropriate the underwriting surplus.", "topic": "Takaful", "topicUz": "Takoful", "standard": "SS 26 (Islamic Insurance)", "difficulty": "Medium", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}, {"id": 94, "question": "Which statement best reflects the Shariah treatment of Waqf assets?", "options": {"A": "The Waqf corpus is withheld from transfer of ownership and its benefit is dedicated to the stipulated purpose; substitution (Istibdal) is allowed only under strict controls.", "B": "The Waqf manager (Nazir) may freely sell Waqf assets whenever a profitable opportunity arises.", "C": "A Waqf automatically dissolves upon the death of the founder (Waqif).", "D": "Waqf may only be established over immovable real estate."}, "type": "mcq", "marked": null, "verified": "A", "explanation": "The essence of Waqf is withholding the corpus and dedicating its usufruct. Sale or substitution of Waqf assets is exceptional and subject to strict conditions serving the interest of the Waqf.", "topic": "Waqf", "topicUz": "Vaqf", "standard": "SS 33 (Waqf)", "difficulty": "Medium", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}, {"id": 95, "question": "A borrower repays a Qard Hasan and, entirely voluntarily and without any prior stipulation, promise, or established custom, adds a gift on top of the principal. What is the ruling on the lender accepting it?", "options": {"A": "Prohibited, because any excess over a loan is riba in all circumstances.", "B": "Permissible, since an unstipulated, non-customary voluntary excess at settlement is regarded as good repayment conduct.", "C": "Permissible only if the excess is below 1% of the principal.", "D": "Permissible only if the lender is an individual, not an institution."}, "type": "mcq", "marked": null, "verified": "B", "explanation": "Riba in Qard arises from a stipulated, promised, or customary excess. A genuinely voluntary gift from the borrower at settlement, with no such stipulation or custom, is permissible.", "topic": "Qard Hasan", "topicUz": "Qarzi hasana", "standard": "SS 19 (Qard)", "difficulty": "Medium", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}, {"id": 96, "question": "A trading company computes Zakah on its business at the end of its lunar (Hijri) year. Which rate applies to its zakatable base (trade inventory, cash, and collectible receivables, net of deductible liabilities)?", "options": {"A": "2.5% of the net zakatable base.", "B": "5% of gross revenue.", "C": "10% of net profit.", "D": "1% of total assets."}, "type": "mcq", "marked": null, "verified": "A", "explanation": "Zakah on trading assets is 2.5% of the net zakatable base for a complete lunar year (2.5775% if computed on a solar-year basis).", "topic": "Zakah", "topicUz": "Zakot", "standard": "SS 35 (Zakah)", "difficulty": "Easy", "status": "draft", "reviewNote": "Qo'shimcha savol (Claude tomonidan tuzilgan) — nashrdan oldin ko'rib chiqing.", "source": "extra"}], "glossary": [{"term": "Riba", "uz": "Foizli ustama", "def": "Qarz yoki ayirboshlashda shartlashilgan har qanday asossiz ustama. Islomda qat'iyan taqiqlangan."}, {"term": "Gharar", "uz": "G'arar", "def": "Shartnomada haddan tashqari noaniqlik — predmet, narx yoki muddat aniq bo'lmasa, bitim haqiqiy emas."}, {"term": "Murabaha", "uz": "Murobaha", "def": "Xarid tannarxi va foyda ustamasi oshkor qilinib sotish. Bank avval mulkni sotib olib, keyin mijozga sotadi."}, {"term": "Tawarruq", "uz": "Tavarruq", "def": "Naqd pul olish uchun tovarni muddatli sotib olib, uchinchi shaxsga naqdga sotish. Qat'iy shartlarga bo'ysunadi (SS 30)."}, {"term": "Salam", "uz": "Salam", "def": "Narxi to'liq oldindan to'lanadigan, yetkazib berish keyinga qoldiriladigan sotuv. Qishloq xo'jaligida keng qo'llanadi."}, {"term": "Istisna", "uz": "Istisno", "def": "Buyurtma asosida ishlab chiqarish/qurish shartnomasi. Narx bo'lib-bo'lib to'lanishi mumkin."}, {"term": "Ijarah", "uz": "Ijara", "def": "Aniq foydani (manfaatni) haq evaziga berish — lizingning shariatga muvofiq shakli."}, {"term": "Sukuk", "uz": "Sukuk", "def": "Aktivlar, loyihalar yoki xizmatlardagi bo'linmagan ulushni ifodalovchi investitsiya sertifikatlari."}, {"term": "Takaful", "uz": "Takoful", "def": "O'zaro yordam tamoyiliga asoslangan islomiy sug'urta: badallar ishtirokchilar jamg'armasiga xayriya sifatida kiradi."}, {"term": "Mudarabah", "uz": "Muzoraba", "def": "Bir tomon kapital, ikkinchi tomon mehnat qo'shadigan sheriklik. Foyda kelishilgan nisbatda, zarar kapital egasida."}, {"term": "Musharakah", "uz": "Mushoraka", "def": "Barcha sheriklar kapital qo'shadigan sheriklik. Zarar kapital ulushiga qat'iy mutanosib taqsimlanadi."}, {"term": "Wakalah", "uz": "Vakola", "def": "Vakillik shartnomasi: bir tomon boshqasini muayyan ish (masalan, investitsiya) uchun vakil qiladi."}, {"term": "Qard", "uz": "Qarz", "def": "Foizsiz qarz (qarzi hasana). Qarz beruvchiga shartlashilgan har qanday manfaat taqiqlanadi."}, {"term": "Rahn", "uz": "Rahn", "def": "Garov: qarz majburiyatini ta'minlash uchun mol-mulkni ushlab turish huquqi."}, {"term": "Kafalah", "uz": "Kafolat", "def": "Uchinchi shaxs majburiyatiga kafillik. Kafolat uchun haq olish bo'yicha qat'iy cheklovlar bor."}, {"term": "Urbun", "uz": "Urbun", "def": "Zaklat (bo'nak) bilan sotuv: xaridor bitimdan voz kechsa, bo'nak sotuvchida qoladi."}, {"term": "Hamish Jiddiyah", "uz": "Jiddiylik garovi", "def": "Majburiy va'dani tasdiqlash uchun qo'yiladigan omonat. Faqat haqiqiy zarar undan qoplanadi."}, {"term": "Khiyar", "uz": "Xiyor", "def": "Shartnomani bekor qilish yoki tasdiqlash huquqi (shart xiyori, ayb xiyori, tadlis xiyori va h.k.)."}]};

const DEFAULT_ADMIN_PW = "muamalat2026";
const LETTERS = ["A", "B", "C", "D", "E"];

/* ================= STORAGE (localStorage, brauzerda saqlanadi) ================= */
/* Eslatma: barcha ma'lumotlar foydalanuvchining o'z brauzerida saqlanadi.
   "shared" parametri saqlab qolingan, lekin bu variantda hamma kalitlar lokal. */
const NS = "muamalat_exam:";
async function sGet(key, shared = false) {
  try {
    const raw = localStorage.getItem(NS + key);
    return raw != null ? JSON.parse(raw) : null;
  } catch (e) { return null; }
}
async function sSet(key, value, shared = false) {
  try { localStorage.setItem(NS + key, JSON.stringify(value)); }
  catch (e) { console.error("storage set failed", e); }
}
async function sDelete(key, shared = false) {
  try { localStorage.removeItem(NS + key); } catch (e) {}
}
async function sList(prefix, shared = false) {
  try {
    const keys = [];
    for (let i = 0; i < localStorage.length; i++) {
      const k = localStorage.key(i);
      if (k && k.startsWith(NS + prefix)) keys.push(k.slice(NS.length));
    }
    return keys;
  } catch (e) { return []; }
}

/* ================= HELPERS ================= */
const STATUS_META = {
  verified: { label: "Tasdiqlangan", cls: "b-verified" },
  review: { label: "Tekshirish kerak", cls: "b-review" },
  draft: { label: "Qoralama", cls: "b-draft" },
};
const DIFF_UZ = { Easy: "Oson", Medium: "O'rta", Hard: "Qiyin" };

function fmtTime(s) {
  const m = Math.floor(s / 60), ss = s % 60;
  return `${String(m).padStart(2, "0")}:${String(ss).padStart(2, "0")}`;
}
function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}
function download(filename, text, type = "application/json") {
  const blob = new Blob([text], { type });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url; a.download = filename; a.click();
  URL.revokeObjectURL(url);
}
function toCSV(questions) {
  const esc = v => `"${String(v ?? "").replace(/"/g, '""')}"`;
  const head = ["id", "question", "A", "B", "C", "D", "type", "marked", "verified", "explanation", "topic", "standard", "difficulty", "status"];
  const rows = questions.map(q => [
    q.id, q.question, q.options.A || "", q.options.B || "", q.options.C || "", q.options.D || "",
    q.type, q.marked || "", q.verified || "", q.explanation, q.topic, q.standard, q.difficulty, q.status
  ].map(esc).join(","));
  return head.join(",") + "\n" + rows.join("\n");
}

/* ================= UI PRIMITIVES ================= */
function Badge({ cls, children }) {
  return <span className={`badge ${cls}`}>{children}</span>;
}
function StatusBadge({ status }) {
  const m = STATUS_META[status] || STATUS_META.draft;
  return <Badge cls={m.cls}>{m.label}</Badge>;
}
function Stat({ icon: Icon, label, value, tone }) {
  return (
    <div className={`stat ${tone || ""}`}>
      <div className="stat-icon"><Icon size={18} /></div>
      <div>
        <div className="stat-value">{value}</div>
        <div className="stat-label">{label}</div>
      </div>
    </div>
  );
}
function Empty({ icon: Icon, title, sub }) {
  return (
    <div className="empty">
      <Icon size={34} strokeWidth={1.4} />
      <div className="empty-title">{title}</div>
      {sub && <div className="empty-sub">{sub}</div>}
    </div>
  );
}

/* ================= QUESTION CARD ================= */
function QuestionCard({ q, isAdmin, onEdit, onDelete, bookmarked, onBookmark }) {
  const [open, setOpen] = useState(false);
  const mismatch = q.marked && q.verified && q.marked !== q.verified;
  return (
    <div className="qcard">
      <div className="qcard-head">
        <div className="qcard-meta">
          <span className="qnum">Q{q.id}</span>
          <StatusBadge status={q.status} />
          <Badge cls="b-topic">{q.topic}</Badge>
          <Badge cls="b-diff">{DIFF_UZ[q.difficulty] || q.difficulty}</Badge>
          {q.type === "tf" && <Badge cls="b-type">To'g'ri / Noto'g'ri</Badge>}
        </div>
        <div className="qcard-actions">
          <button className="icon-btn" title="Xatcho'p" onClick={() => onBookmark(q.id)}>
            {bookmarked ? <BookmarkCheck size={17} className="gold" /> : <Bookmark size={17} />}
          </button>
          {isAdmin && (
            <>
              <button className="icon-btn" title="Tahrirlash" onClick={() => onEdit(q)}><Pencil size={16} /></button>
              <button className="icon-btn danger" title="O'chirish" onClick={() => onDelete(q.id)}><Trash2 size={16} /></button>
            </>
          )}
        </div>
      </div>
      <p className="qtext">{q.question}</p>
      <div className="opts">
        {Object.entries(q.options).map(([L, txt]) => {
          const isV = q.verified === L, isM = q.marked === L;
          return (
            <div key={L} className={`opt ${isV ? "opt-correct" : ""} ${mismatch && isM && !isV ? "opt-marked" : ""}`}>
              <span className="opt-letter">{L}</span>
              <span>{txt}</span>
              {isV && <CheckCircle2 size={15} className="opt-ic ok" />}
            </div>
          );
        })}
      </div>
      {mismatch && (
        <div className="warn">
          <AlertTriangle size={15} />
          Fayldagi belgilangan javob ({q.marked}) tasdiqlangan javobdan ({q.verified}) farq qiladi — diqqat bilan tekshiring.
        </div>
      )}
      {q.status === "review" && q.reviewNote && (
        <div className="warn soft"><AlertTriangle size={15} />{q.reviewNote}</div>
      )}
      <button className="link-btn" onClick={() => setOpen(o => !o)}>
        {open ? "Izohni yashirish" : "Izohni ko'rsatish"}
      </button>
      {open && (
        <div className="expl">
          <div className="expl-row"><b>Izoh:</b> {q.explanation || "—"}</div>
          <div className="expl-row"><b>Mavzu:</b> {q.topic}{q.topicUz ? ` (${q.topicUz})` : ""}</div>
          <div className="expl-row"><b>AAOIFI standarti:</b> {q.standard || "Aniqlanmagan"}</div>
          {q.marked && <div className="expl-row"><b>Fayldagi belgilangan javob:</b> {q.marked} · <b>Tasdiqlangan javob:</b> {q.verified || "Tekshirilmoqda"}</div>}
        </div>
      )}
    </div>
  );
}

/* ================= QUESTION EDITOR ================= */
function QuestionEditor({ initial, topics, onSave, onCancel }) {
  const blank = {
    id: null, question: "", options: { A: "", B: "", C: "", D: "" }, type: "mcq",
    marked: null, verified: "A", explanation: "", topic: "", topicUz: "",
    standard: "", difficulty: "Medium", status: "draft", reviewNote: "", source: "manual"
  };
  const [f, setF] = useState(initial ? JSON.parse(JSON.stringify(initial)) : blank);
  const set = (k, v) => setF(p => ({ ...p, [k]: v }));
  const setOpt = (L, v) => setF(p => ({ ...p, options: { ...p.options, [L]: v } }));
  const letters = f.type === "tf" ? ["A", "B"] : ["A", "B", "C", "D"];

  const save = () => {
    if (!f.question.trim()) return alert("Savol matnini kiriting.");
    const opts = {};
    letters.forEach(L => { if (f.options[L]?.trim()) opts[L] = f.options[L].trim(); });
    if (Object.keys(opts).length < 2) return alert("Kamida 2 ta javob varianti kerak.");
    if (!opts[f.verified]) return alert("Tasdiqlangan javob mavjud variantlardan biri bo'lishi kerak.");
    onSave({ ...f, options: opts });
  };

  return (
    <div className="editor">
      <h3 className="ed-title">{initial ? `Q${initial.id} ni tahrirlash` : "Yangi savol qo'shish"}</h3>
      <label className="fld">Savol matni (inglizcha bo'lishi mumkin)
        <textarea rows={4} value={f.question} onChange={e => set("question", e.target.value)} />
      </label>
      <div className="row2">
        <label className="fld">Savol turi
          <select value={f.type} onChange={e => set("type", e.target.value)}>
            <option value="mcq">MCQ (A/B/C/D)</option>
            <option value="tf">To'g'ri / Noto'g'ri</option>
          </select>
        </label>
        <label className="fld">Tasdiqlangan javob
          <select value={f.verified || ""} onChange={e => set("verified", e.target.value)}>
            {letters.map(L => <option key={L} value={L}>{L}</option>)}
          </select>
        </label>
      </div>
      {letters.map(L => (
        <label key={L} className="fld">Variant {L}
          <input value={f.options[L] || ""} onChange={e => setOpt(L, e.target.value)}
            placeholder={f.type === "tf" ? (L === "A" ? "True" : "False") : ""} />
        </label>
      ))}
      <label className="fld">Izoh (explanation)
        <textarea rows={3} value={f.explanation} onChange={e => set("explanation", e.target.value)} />
      </label>
      <div className="row2">
        <label className="fld">Mavzu (topic)
          <input list="topic-list" value={f.topic} onChange={e => set("topic", e.target.value)} />
          <datalist id="topic-list">{topics.map(t => <option key={t} value={t} />)}</datalist>
        </label>
        <label className="fld">Mavzu (o'zbekcha, ixtiyoriy)
          <input value={f.topicUz || ""} onChange={e => set("topicUz", e.target.value)} />
        </label>
      </div>
      <div className="row2">
        <label className="fld">AAOIFI standarti
          <input value={f.standard || ""} onChange={e => set("standard", e.target.value)} placeholder="Masalan: SS 8 (Murabaha)" />
        </label>
        <label className="fld">Qiyinlik darajasi
          <select value={f.difficulty} onChange={e => set("difficulty", e.target.value)}>
            <option value="Easy">Oson</option><option value="Medium">O'rta</option><option value="Hard">Qiyin</option>
          </select>
        </label>
      </div>
      <div className="row2">
        <label className="fld">Holati
          <select value={f.status} onChange={e => set("status", e.target.value)}>
            <option value="verified">Tasdiqlangan</option>
            <option value="review">Tekshirish kerak</option>
            <option value="draft">Qoralama</option>
          </select>
        </label>
        <label className="fld">Fayldagi belgilangan javob (ixtiyoriy)
          <select value={f.marked || ""} onChange={e => set("marked", e.target.value || null)}>
            <option value="">—</option>
            {letters.map(L => <option key={L} value={L}>{L}</option>)}
          </select>
        </label>
      </div>
      <label className="fld">Tekshiruv izohi (ixtiyoriy)
        <input value={f.reviewNote || ""} onChange={e => set("reviewNote", e.target.value)} />
      </label>
      <div className="ed-actions">
        <button className="btn primary" onClick={save}><Save size={15} /> Saqlash</button>
        <button className="btn ghost" onClick={onCancel}><X size={15} /> Bekor qilish</button>
      </div>
    </div>
  );
}

/* ================= MAIN APP ================= */
export default function App() {
  const [theme, setTheme] = useState("light");
  const [page, setPage] = useState("home");
  const [isAdmin, setIsAdmin] = useState(false);
  const [showLogin, setShowLogin] = useState(false);
  const [questions, setQuestions] = useState(SEED.questions);
  const [progress, setProgress] = useState({}); // {qid: {correct: bool}}
  const [bookmarks, setBookmarks] = useState([]);
  const [studentName, setStudentName] = useState("");
  const [loaded, setLoaded] = useState(false);
  const [toast, setToast] = useState(null);

  const notify = (msg) => { setToast(msg); setTimeout(() => setToast(null), 2600); };

  /* load persisted state */
  useEffect(() => {
    (async () => {
      const [bank, prog, bms, name] = await Promise.all([
        sGet("qbank_v1", true), sGet("progress_v1"), sGet("bookmarks_v1"), sGet("student_name")
      ]);
      if (bank && Array.isArray(bank.questions) && bank.questions.length) setQuestions(bank.questions);
      if (prog) setProgress(prog);
      if (bms) setBookmarks(bms);
      if (name) setStudentName(name);
      setLoaded(true);
    })();
  }, []);

  const persistBank = useCallback(async (qs) => {
    setQuestions(qs);
    await sSet("qbank_v1", { questions: qs, updated: Date.now() }, true);
  }, []);
  const persistProgress = useCallback(async (p) => { setProgress(p); await sSet("progress_v1", p); }, []);
  const persistBookmarks = useCallback(async (b) => { setBookmarks(b); await sSet("bookmarks_v1", b); }, []);

  const toggleBookmark = (id) => {
    const b = bookmarks.includes(id) ? bookmarks.filter(x => x !== id) : [...bookmarks, id];
    persistBookmarks(b);
  };
  const recordAnswer = (qid, correct) => {
    persistProgress({ ...progress, [qid]: { correct, at: Date.now() } });
  };

  const topics = useMemo(() => [...new Set(questions.map(q => q.topic))].sort(), [questions]);
  const standards = useMemo(() => [...new Set(questions.map(q => q.standard).filter(Boolean))].sort(), [questions]);

  const stats = useMemo(() => {
    const attempted = Object.keys(progress).length;
    const correct = Object.values(progress).filter(p => p.correct).length;
    return {
      total: questions.length,
      verified: questions.filter(q => q.status === "verified").length,
      review: questions.filter(q => q.status === "review").length,
      draft: questions.filter(q => q.status === "draft").length,
      attempted, correct, wrong: attempted - correct,
      bookmarked: bookmarks.length,
    };
  }, [questions, progress, bookmarks]);

  /* admin auth */
  const tryLogin = async (pw) => {
    const cfg = await sGet("admin_cfg", true);
    const real = cfg?.pw || DEFAULT_ADMIN_PW;
    if (pw === real) { setIsAdmin(true); setShowLogin(false); setPage("admin"); notify("Admin rejimiga kirdingiz."); }
    else alert("Parol noto'g'ri.");
  };
  const changePassword = async (pw) => {
    if (!pw || pw.length < 6) return alert("Parol kamida 6 belgidan iborat bo'lsin.");
    await sSet("admin_cfg", { pw }, true);
    notify("Admin paroli yangilandi.");
  };
  const logout = () => { setIsAdmin(false); setPage("home"); notify("Talaba rejimiga qaytdingiz."); };

  const saveResult = async (result) => {
    const key = `results:${Date.now()}_${Math.random().toString(36).slice(2, 7)}`;
    await sSet(key, result, true);
  };

  const NAV = [
    { id: "home", label: "Bosh sahifa", icon: Home },
    { id: "bank", label: "Savollar bazasi", icon: Library },
    { id: "study", label: "O'rganish", icon: BookOpen },
    { id: "exam", label: "Imtihon", icon: Timer },
    { id: "cards", label: "Flesh-kartalar", icon: Layers },
    { id: "topics", label: "Mavzular", icon: BarChart3 },
    { id: "glossary", label: "Lug'at", icon: Languages },
    ...(isAdmin ? [{ id: "admin", label: "Admin", icon: Shield }] : []),
  ];

  return (
    <div className={`app ${theme}`}>
      <style>{CSS}</style>

      {/* HEADER */}
      <header className="hdr">
        <div className="hdr-inner">
          <div className="brand" onClick={() => setPage("home")}>
            <div className="brand-mark"><StarMark /></div>
            <div>
              <div className="brand-name">Al Muamalat</div>
              <div className="brand-sub">AAOIFI imtihon tayyorgarligi</div>
            </div>
          </div>
          <div className="hdr-right">
            {isAdmin && <span className="admin-chip"><Shield size={13} /> Admin</span>}
            <button className="icon-btn" title="Tungi/kunduzgi rejim" onClick={() => setTheme(t => t === "light" ? "dark" : "light")}>
              {theme === "light" ? <Moon size={17} /> : <Sun size={17} />}
            </button>
          </div>
        </div>
        <nav className="nav">
          {NAV.map(n => (
            <button key={n.id} className={`nav-btn ${page === n.id ? "on" : ""}`} onClick={() => setPage(n.id)}>
              <n.icon size={15} /><span>{n.label}</span>
            </button>
          ))}
        </nav>
      </header>

      <main className="main">
        {!loaded ? <div className="loading">Yuklanmoqda…</div> : (
          <>
            {page === "home" && <Dashboard stats={stats} topics={topics} questions={questions} setPage={setPage} studentName={studentName}
              setStudentName={async n => { setStudentName(n); await sSet("student_name", n); }} isAdmin={isAdmin}
              resetProgress={async () => { if (confirm("Barcha o'quv natijalaringiz o'chiriladi. Davom etasizmi?")) { await persistProgress({}); await persistBookmarks([]); notify("Natijalar tozalandi."); } }} />}
            {page === "bank" && <Bank questions={questions} topics={topics} standards={standards} isAdmin={isAdmin}
              bookmarks={bookmarks} onBookmark={toggleBookmark}
              onEdit={q => { setPage("admin"); window.__editQ = q; }} 
              onDelete={async id => { if (confirm(`Q${id} o'chirilsinmi?`)) { await persistBank(questions.filter(q => q.id !== id)); notify("Savol o'chirildi."); } }} />}
            {page === "study" && <Study questions={questions} topics={topics} bookmarks={bookmarks} onBookmark={toggleBookmark}
              recordAnswer={recordAnswer} isAdmin={isAdmin}
              markReview={async id => { await persistBank(questions.map(q => q.id === id ? { ...q, status: "review" } : q)); notify(`Q${id} "Tekshirish kerak" deb belgilandi.`); }} />}
            {page === "exam" && <Exam questions={questions} recordAnswer={recordAnswer} saveResult={saveResult} studentName={studentName}
              setStudentName={async n => { setStudentName(n); await sSet("student_name", n); }} />}
            {page === "cards" && <Flashcards questions={questions} />}
            {page === "topics" && <Topics questions={questions} progress={progress} />}
            {page === "glossary" && <Glossary />}
            {page === "admin" && isAdmin && <Admin questions={questions} topics={topics} persistBank={persistBank}
              changePassword={changePassword} notify={notify} />}
            {page === "admin" && !isAdmin && <Empty icon={Lock} title="Bu bo'lim faqat administrator uchun" sub="Pastdagi “Admin kirish” tugmasidan foydalaning." />}
          </>
        )}
      </main>

      <footer className="ftr">
        <div>© {new Date().getFullYear()} Al Muamalat Consulting · Islomiy Moliya ta'limi</div>
        {isAdmin
          ? <button className="link-btn" onClick={logout}><LogOut size={13} /> Admin rejimidan chiqish</button>
          : <button className="link-btn subtle" onClick={() => setShowLogin(true)}><Lock size={12} /> Admin kirish</button>}
      </footer>

      {showLogin && <LoginModal onClose={() => setShowLogin(false)} onLogin={tryLogin} />}
      {toast && <div className="toast">{toast}</div>}
    </div>
  );
}

function StarMark() {
  return (
    <svg viewBox="0 0 40 40" width="26" height="26" aria-hidden>
      <g fill="none" stroke="var(--gold)" strokeWidth="1.6">
        <path d="M20 3 L24.8 15.2 L37 20 L24.8 24.8 L20 37 L15.2 24.8 L3 20 L15.2 15.2 Z" />
        <circle cx="20" cy="20" r="5.2" />
      </g>
    </svg>
  );
}

function LoginModal({ onClose, onLogin }) {
  const [pw, setPw] = useState("");
  const [show, setShow] = useState(false);
  return (
    <div className="modal-bg" onClick={onClose}>
      <div className="modal" onClick={e => e.stopPropagation()}>
        <h3><Lock size={16} /> Admin kirish</h3>
        <p className="modal-sub">Savollarni boshqarish faqat administrator uchun. Talabalar bu parolsiz faqat test yechish rejimida ishlaydi.</p>
        <div className="pw-row">
          <input type={show ? "text" : "password"} value={pw} placeholder="Admin paroli"
            onChange={e => setPw(e.target.value)} onKeyDown={e => e.key === "Enter" && onLogin(pw)} autoFocus />
          <button className="icon-btn" onClick={() => setShow(s => !s)}>{show ? <EyeOff size={15} /> : <Eye size={15} />}</button>
        </div>
        <div className="ed-actions">
          <button className="btn primary" onClick={() => onLogin(pw)}>Kirish</button>
          <button className="btn ghost" onClick={onClose}>Bekor qilish</button>
        </div>
      </div>
    </div>
  );
}

/* ================= DASHBOARD ================= */
function Dashboard({ stats, topics, questions, setPage, studentName, setStudentName, resetProgress, isAdmin }) {
  const topicCounts = useMemo(() => {
    const m = {};
    questions.forEach(q => { m[q.topic] = (m[q.topic] || 0) + 1; });
    return Object.entries(m).sort((a, b) => b[1] - a[1]).slice(0, 8);
  }, [questions]);
  const acc = stats.attempted ? Math.round(stats.correct / stats.attempted * 100) : 0;

  return (
    <div className="page">
      <section className="hero">
        <div className="hero-txt">
          <div className="eyebrow">Al Muamalat Consulting · AAOIFI o'quv markazi</div>
          <h1>Islomiy Moliya bo'yicha imtihonga tayyorlaning</h1>
          <p>AAOIFI shariat standartlariga asoslangan {stats.total} ta savol: o'rganing, mashq qiling va imtihon rejimida bilimingizni sinang.</p>
          <div className="hero-btns">
            <button className="btn primary" onClick={() => setPage("study")}><BookOpen size={15} /> O'rganish rejimi</button>
            <button className="btn gold" onClick={() => setPage("exam")}><Timer size={15} /> Imtihon rejimi</button>
            {isAdmin && <button className="btn ghost" onClick={() => setPage("admin")}><Plus size={15} /> Savol qo'shish / tahrirlash</button>}
          </div>
        </div>
        <div className="hero-pattern" aria-hidden />
      </section>

      <div className="grid4">
        <Stat icon={Library} label="Jami savollar" value={stats.total} />
        <Stat icon={CheckCircle2} label="Tasdiqlangan" value={stats.verified} tone="ok" />
        <Stat icon={AlertTriangle} label="Tekshirish kerak" value={stats.review} tone="amber" />
        <Stat icon={Sparkles} label="Qo'shimcha (qoralama)" value={stats.draft} />
      </div>

      <div className="two-col">
        <div className="card">
          <h3 className="card-title">Sizning natijangiz</h3>
          {studentName ? <p className="muted">Talaba: <b>{studentName}</b></p> :
            <label className="fld">Ismingizni kiriting (natijalar uchun)
              <input placeholder="F.I.Sh" onKeyDown={e => { if (e.key === "Enter" && e.target.value.trim()) setStudentName(e.target.value.trim()); }}
                onBlur={e => e.target.value.trim() && setStudentName(e.target.value.trim())} />
            </label>}
          <div className="prog-row">
            <div><span className="big">{stats.attempted}</span> urinish</div>
            <div className="ok-t"><span className="big">{stats.correct}</span> to'g'ri</div>
            <div className="bad-t"><span className="big">{stats.wrong}</span> noto'g'ri</div>
            <div className="gold-t"><span className="big">{stats.bookmarked}</span> xatcho'p</div>
          </div>
          <div className="bar"><div className="bar-fill" style={{ width: `${acc}%` }} /></div>
          <div className="muted small">Aniqlik: {acc}%</div>
          <button className="btn ghost small" onClick={resetProgress}><RotateCcw size={14} /> Natijalarni tozalash</button>
        </div>
        <div className="card">
          <h3 className="card-title">Savollar mavzular bo'yicha</h3>
          {topicCounts.map(([t, c]) => (
            <div key={t} className="topic-row">
              <span>{t}</span>
              <div className="topic-bar"><div style={{ width: `${c / stats.total * 100 * 3}%` }} /></div>
              <b>{c}</b>
            </div>
          ))}
          <button className="link-btn" onClick={() => setPage("topics")}>Barcha mavzularni ko'rish →</button>
        </div>
      </div>

      <div className="note">
        <AlertTriangle size={15} />
        Belgilangan javoblar import qilingan fayldan olingan. Tasdiqlangan javoblarni AAOIFI shariat standartlari bilan solishtirib tekshirish tavsiya etiladi. “Tekshirish kerak” bo'limidagi savollar qo'lda ko'rib chiqilishi lozim.
      </div>
    </div>
  );
}

/* ================= QUESTION BANK ================= */
function Bank({ questions, topics, standards, isAdmin, bookmarks, onBookmark, onEdit, onDelete }) {
  const [search, setSearch] = useState("");
  const [fTopic, setFTopic] = useState("");
  const [fStd, setFStd] = useState("");
  const [fDiff, setFDiff] = useState("");
  const [fStatus, setFStatus] = useState("");
  const [fType, setFType] = useState("");
  const [onlyBm, setOnlyBm] = useState(false);
  const [shown, setShown] = useState(20);

  const filtered = useMemo(() => questions.filter(q => {
    if (search && !(q.question + " " + Object.values(q.options).join(" ") + " " + q.topic + " " + (q.standard || "")).toLowerCase().includes(search.toLowerCase())) return false;
    if (fTopic && q.topic !== fTopic) return false;
    if (fStd && q.standard !== fStd) return false;
    if (fDiff && q.difficulty !== fDiff) return false;
    if (fStatus && q.status !== fStatus) return false;
    if (fType && q.type !== fType) return false;
    if (onlyBm && !bookmarks.includes(q.id)) return false;
    return true;
  }), [questions, search, fTopic, fStd, fDiff, fStatus, fType, onlyBm, bookmarks]);

  return (
    <div className="page">
      <h2 className="pg-title">Savollar bazasi <span className="count">{filtered.length} ta</span></h2>
      <div className="filters card">
        <div className="search-row">
          <Search size={16} />
          <input placeholder="Savol, mavzu yoki standart bo'yicha qidirish…" value={search} onChange={e => { setSearch(e.target.value); setShown(20); }} />
        </div>
        <div className="filter-row">
          <select value={fTopic} onChange={e => setFTopic(e.target.value)}>
            <option value="">Barcha mavzular</option>
            {topics.map(t => <option key={t} value={t}>{t}</option>)}
          </select>
          <select value={fStd} onChange={e => setFStd(e.target.value)}>
            <option value="">Barcha standartlar</option>
            {standards.map(s => <option key={s} value={s}>{s}</option>)}
          </select>
          <select value={fDiff} onChange={e => setFDiff(e.target.value)}>
            <option value="">Qiyinlik: barchasi</option>
            <option value="Easy">Oson</option><option value="Medium">O'rta</option><option value="Hard">Qiyin</option>
          </select>
          <select value={fStatus} onChange={e => setFStatus(e.target.value)}>
            <option value="">Holati: barchasi</option>
            <option value="verified">Tasdiqlangan</option><option value="review">Tekshirish kerak</option><option value="draft">Qoralama</option>
          </select>
          <select value={fType} onChange={e => setFType(e.target.value)}>
            <option value="">Turi: barchasi</option>
            <option value="mcq">MCQ</option><option value="tf">To'g'ri/Noto'g'ri</option>
          </select>
          <label className="chk"><input type="checkbox" checked={onlyBm} onChange={e => setOnlyBm(e.target.checked)} /> Faqat xatcho'plar</label>
        </div>
      </div>
      {filtered.length === 0
        ? <Empty icon={Search} title="Hech narsa topilmadi" sub="Filtrlarni o'zgartirib ko'ring." />
        : filtered.slice(0, shown).map(q => (
          <QuestionCard key={q.id} q={q} isAdmin={isAdmin} onEdit={onEdit} onDelete={onDelete}
            bookmarked={bookmarks.includes(q.id)} onBookmark={onBookmark} />
        ))}
      {shown < filtered.length && <button className="btn ghost center" onClick={() => setShown(s => s + 20)}>Yana ko'rsatish ({filtered.length - shown} qoldi)</button>}
    </div>
  );
}

/* ================= STUDY MODE ================= */
function Study({ questions, topics, bookmarks, onBookmark, recordAnswer, isAdmin, markReview }) {
  const [fTopic, setFTopic] = useState("");
  const pool = useMemo(() => questions.filter(q => !fTopic || q.topic === fTopic), [questions, fTopic]);
  const [i, setI] = useState(0);
  const [sel, setSel] = useState(null);
  const q = pool[Math.min(i, pool.length - 1)];
  useEffect(() => { setI(0); setSel(null); }, [fTopic]);
  if (!q) return <div className="page"><Empty icon={BookOpen} title="Savollar yo'q" /></div>;
  const answered = sel !== null;
  const correct = answered && sel === q.verified;

  const choose = (L) => {
    if (answered) return;
    setSel(L);
    recordAnswer(q.id, L === q.verified);
  };
  return (
    <div className="page narrow">
      <div className="study-top">
        <h2 className="pg-title">O'rganish rejimi</h2>
        <select value={fTopic} onChange={e => setFTopic(e.target.value)}>
          <option value="">Barcha mavzular</option>
          {topics.map(t => <option key={t} value={t}>{t}</option>)}
        </select>
      </div>
      <div className="muted small">Savol {i + 1} / {pool.length}</div>
      <div className="qcard focus">
        <div className="qcard-head">
          <div className="qcard-meta">
            <span className="qnum">Q{q.id}</span>
            <StatusBadge status={q.status} />
            <Badge cls="b-topic">{q.topic}</Badge>
            <Badge cls="b-diff">{DIFF_UZ[q.difficulty]}</Badge>
          </div>
          <div className="qcard-actions">
            <button className="icon-btn" onClick={() => onBookmark(q.id)}>
              {bookmarks.includes(q.id) ? <BookmarkCheck size={17} className="gold" /> : <Bookmark size={17} />}
            </button>
          </div>
        </div>
        <p className="qtext lg">{q.question}</p>
        <div className="opts">
          {Object.entries(q.options).map(([L, txt]) => {
            let cls = "opt sel";
            if (answered) {
              if (L === q.verified) cls += " opt-correct";
              else if (L === sel) cls += " opt-wrong";
            }
            return (
              <button key={L} className={cls} onClick={() => choose(L)} disabled={answered}>
                <span className="opt-letter">{L}</span><span>{txt}</span>
                {answered && L === q.verified && <CheckCircle2 size={16} className="opt-ic ok" />}
                {answered && L === sel && L !== q.verified && <XCircle size={16} className="opt-ic bad" />}
              </button>
            );
          })}
        </div>
        {answered && (
          <div className={`fb ${correct ? "fb-ok" : "fb-bad"}`}>
            {correct ? <><CheckCircle2 size={16} /> To'g'ri javob!</> : <><XCircle size={16} /> Noto'g'ri. To'g'ri javob: <b>{q.verified}</b></>}
            <div className="fb-expl">{q.explanation}</div>
            <div className="fb-meta">Mavzu: <b>{q.topic}</b> · Standart: <b>{q.standard || "—"}</b></div>
          </div>
        )}
        <div className="study-nav">
          <button className="btn ghost" disabled={i === 0} onClick={() => { setI(i - 1); setSel(null); }}><ChevronLeft size={15} /> Oldingi</button>
          {isAdmin && q.status !== "review" &&
            <button className="btn ghost small" onClick={() => markReview(q.id)}><AlertTriangle size={14} /> Tekshirish kerak</button>}
          <button className="btn primary" disabled={i >= pool.length - 1} onClick={() => { setI(i + 1); setSel(null); }}>Keyingi <ChevronRight size={15} /></button>
        </div>
      </div>
    </div>
  );
}

/* ================= EXAM MODE ================= */
function Exam({ questions, recordAnswer, saveResult, studentName, setStudentName }) {
  const [phase, setPhase] = useState("setup"); // setup | run | done
  const [count, setCount] = useState(25);
  const [exam, setExam] = useState([]);
  const [answers, setAnswers] = useState({});
  const [i, setI] = useState(0);
  const [timeLeft, setTimeLeft] = useState(0);
  const [name, setName] = useState(studentName || "");
  const timerRef = useRef(null);

  const start = () => {
    const n = count === -1 ? questions.length : Math.min(count, questions.length);
    const qs = shuffle(questions).slice(0, n);
    setExam(qs); setAnswers({}); setI(0);
    setTimeLeft(n * 60); // 1 daqiqa har bir savolga
    setPhase("run");
    if (name.trim() && name.trim() !== studentName) setStudentName(name.trim());
  };

  useEffect(() => {
    if (phase !== "run") return;
    timerRef.current = setInterval(() => setTimeLeft(t => {
      if (t <= 1) { clearInterval(timerRef.current); submit(); return 0; }
      return t - 1;
    }), 1000);
    return () => clearInterval(timerRef.current);
    // eslint-disable-next-line
  }, [phase]);

  const submitRef = useRef();
  const submit = () => submitRef.current && submitRef.current();
  submitRef.current = () => {
    clearInterval(timerRef.current);
    exam.forEach(q => { if (answers[q.id]) recordAnswer(q.id, answers[q.id] === q.verified); });
    const score = exam.filter(q => answers[q.id] === q.verified).length;
    saveResult({
      name: (name || studentName || "Nomsiz talaba").trim(),
      score, total: exam.length,
      pct: Math.round(score / exam.length * 100),
      date: new Date().toISOString(),
    });
    setPhase("done");
  };

  if (phase === "setup") return (
    <div className="page narrow">
      <h2 className="pg-title">Imtihon rejimi</h2>
      <div className="card">
        <label className="fld">Ismingiz (natija administratorga ko'rinadi)
          <input value={name} onChange={e => setName(e.target.value)} placeholder="F.I.Sh" />
        </label>
        <div className="fld">Savollar soni
          <div className="chip-row">
            {[10, 25, 50, -1].map(n => (
              <button key={n} className={`chip ${count === n ? "on" : ""}`} onClick={() => setCount(n)}>
                {n === -1 ? `Barchasi (${questions.length})` : n}
              </button>
            ))}
          </div>
        </div>
        <p className="muted small">Savollar tasodifiy tartibda beriladi. Vaqt: har bir savolga 1 daqiqa. Javoblar imtihon yakunlangunicha ko'rsatilmaydi.</p>
        <button className="btn gold" onClick={start}><Timer size={15} /> Imtihonni boshlash</button>
      </div>
    </div>
  );

  if (phase === "run") {
    const q = exam[i];
    const answeredCount = Object.keys(answers).length;
    return (
      <div className="page narrow">
        <div className="exam-top">
          <div className={`timer ${timeLeft < 60 ? "danger-t" : ""}`}><Timer size={15} /> {fmtTime(timeLeft)}</div>
          <div className="muted">Savol {i + 1}/{exam.length} · Javob berilgan: {answeredCount}</div>
          <button className="btn gold small" onClick={() => confirm("Imtihonni yakunlaysizmi?") && submit()}>Yakunlash</button>
        </div>
        <div className="qcard focus">
          <p className="qtext lg">{q.question}</p>
          <div className="opts">
            {Object.entries(q.options).map(([L, txt]) => (
              <button key={L} className={`opt sel ${answers[q.id] === L ? "opt-picked" : ""}`}
                onClick={() => setAnswers(a => ({ ...a, [q.id]: L }))}>
                <span className="opt-letter">{L}</span><span>{txt}</span>
              </button>
            ))}
          </div>
          <div className="study-nav">
            <button className="btn ghost" disabled={i === 0} onClick={() => setI(i - 1)}><ChevronLeft size={15} /> Oldingi</button>
            <button className="btn primary" disabled={i >= exam.length - 1} onClick={() => setI(i + 1)}>Keyingi <ChevronRight size={15} /></button>
          </div>
        </div>
        <div className="dots">
          {exam.map((qq, idx) => (
            <button key={qq.id} className={`dot ${answers[qq.id] ? "filled" : ""} ${idx === i ? "cur" : ""}`} onClick={() => setI(idx)}>{idx + 1}</button>
          ))}
        </div>
      </div>
    );
  }

  /* done */
  const score = exam.filter(q => answers[q.id] === q.verified).length;
  const pct = Math.round(score / exam.length * 100);
  const wrong = exam.filter(q => answers[q.id] !== q.verified);
  return (
    <div className="page narrow">
      <div className="card center-txt">
        <div className={`score-ring ${pct >= 70 ? "ok-ring" : pct >= 50 ? "mid-ring" : "bad-ring"}`}>{pct}%</div>
        <h2>{score} / {exam.length} to'g'ri</h2>
        <p className="muted">{pct >= 70 ? "Ajoyib natija! Davom eting." : pct >= 50 ? "Yaxshi boshlanish — xatolarni ko'rib chiqing." : "Xatolar ustida ishlash uchun O'rganish rejimidan foydalaning."}</p>
        <button className="btn primary" onClick={() => setPhase("setup")}><RotateCcw size={15} /> Yana urinish</button>
      </div>
      {wrong.length > 0 && <>
        <h3 className="pg-title">Xato javoblar tahlili ({wrong.length})</h3>
        {wrong.map(q => (
          <div key={q.id} className="qcard">
            <p className="qtext">{q.question}</p>
            <div className="fb fb-bad">
              Sizning javobingiz: <b>{answers[q.id] || "javob berilmagan"}</b> · To'g'ri javob: <b>{q.verified}</b>
              <div className="fb-expl">{q.explanation}</div>
              <div className="fb-meta">Mavzu: <b>{q.topic}</b> · Standart: <b>{q.standard || "—"}</b></div>
            </div>
          </div>
        ))}
      </>}
    </div>
  );
}

/* ================= FLASHCARDS ================= */
function Flashcards({ questions }) {
  const [deck, setDeck] = useState(() => shuffle(questions));
  const [i, setI] = useState(0);
  const [flip, setFlip] = useState(false);
  const q = deck[i];
  if (!q) return <div className="page"><Empty icon={Layers} title="Kartalar yo'q" /></div>;
  return (
    <div className="page narrow center-txt">
      <h2 className="pg-title">Flesh-kartalar</h2>
      <div className="muted small">Karta {i + 1} / {deck.length} — kartani bosib ag'daring</div>
      <div className={`fcard ${flip ? "flipped" : ""}`} onClick={() => setFlip(f => !f)}>
        <div className="fcard-inner">
          <div className="fcard-face front">
            <div className="fcard-tag">SAVOL · Q{q.id} · {q.topic}</div>
            <p>{q.question}</p>
            <div className="fcard-hint">Javobni ko'rish uchun bosing</div>
          </div>
          <div className="fcard-face back">
            <div className="fcard-tag gold-t">JAVOB: {q.verified}{q.options[q.verified] ? ` — ${q.options[q.verified]}` : ""}</div>
            <p className="small">{q.explanation}</p>
            <div className="fcard-hint">{q.standard || ""}</div>
          </div>
        </div>
      </div>
      <div className="study-nav center">
        <button className="btn ghost" disabled={i === 0} onClick={() => { setI(i - 1); setFlip(false); }}><ChevronLeft size={15} /> Oldingi</button>
        <button className="btn ghost" onClick={() => { setDeck(shuffle(questions)); setI(0); setFlip(false); }}><RotateCcw size={14} /> Aralashtirish</button>
        <button className="btn primary" disabled={i >= deck.length - 1} onClick={() => { setI(i + 1); setFlip(false); }}>Keyingi <ChevronRight size={15} /></button>
      </div>
    </div>
  );
}

/* ================= TOPICS MAP ================= */
function Topics({ questions, progress }) {
  const map = useMemo(() => {
    const m = {};
    questions.forEach(q => {
      if (!m[q.topic]) m[q.topic] = { total: 0, verified: 0, review: 0, attempted: 0, correct: 0, uz: q.topicUz, standards: new Set() };
      const t = m[q.topic];
      t.total++;
      if (q.status === "verified") t.verified++;
      if (q.status === "review") t.review++;
      if (q.standard) q.standard.split("/").forEach(s => t.standards.add(s.trim()));
      if (progress[q.id]) { t.attempted++; if (progress[q.id].correct) t.correct++; }
    });
    return Object.entries(m).sort((a, b) => b[1].total - a[1].total);
  }, [questions, progress]);
  return (
    <div className="page">
      <h2 className="pg-title">Mavzular va standartlar xaritasi</h2>
      <div className="topic-grid">
        {map.map(([t, d]) => (
          <div key={t} className="card topic-card">
            <div className="topic-head"><b>{t}</b>{d.uz && <span className="muted small"> · {d.uz}</span>}</div>
            <div className="muted small">{[...d.standards].join(" · ") || "Standart aniqlanmagan"}</div>
            <div className="topic-stats">
              <span>{d.total} savol</span>
              <span className="ok-t">{d.verified} tasdiqlangan</span>
              {d.review > 0 && <span className="amber-t">{d.review} tekshiruvda</span>}
            </div>
            <div className="bar thin"><div className="bar-fill" style={{ width: `${d.attempted ? d.correct / d.attempted * 100 : 0}%` }} /></div>
            <div className="muted small">Siz: {d.attempted}/{d.total} urinish · {d.attempted ? Math.round(d.correct / d.attempted * 100) : 0}% aniqlik</div>
          </div>
        ))}
      </div>
    </div>
  );
}

/* ================= GLOSSARY ================= */
function Glossary() {
  const [s, setS] = useState("");
  const items = SEED.glossary.filter(g => (g.term + g.uz + g.def).toLowerCase().includes(s.toLowerCase()));
  return (
    <div className="page narrow">
      <h2 className="pg-title">Islomiy Moliya atamalari lug'ati</h2>
      <div className="search-row card"><Search size={16} /><input placeholder="Atama qidirish…" value={s} onChange={e => setS(e.target.value)} /></div>
      {items.map(g => (
        <div key={g.term} className="gloss card">
          <div className="gloss-term">{g.term} <span className="gloss-uz">{g.uz}</span></div>
          <p>{g.def}</p>
        </div>
      ))}
    </div>
  );
}

/* ================= ADMIN ================= */
function Admin({ questions, topics, persistBank, changePassword, notify }) {
  const [tab, setTab] = useState(window.__editQ ? "edit" : "list");
  const [editing, setEditing] = useState(window.__editQ || null);
  const [results, setResults] = useState(null);
  const [newPw, setNewPw] = useState("");
  const [importTxt, setImportTxt] = useState("");
  const fileRef = useRef();
  useEffect(() => { window.__editQ = null; }, []);

  const loadResults = async () => {
    const keys = await sList("results:", true);
    const items = [];
    for (const k of keys.slice(-100)) {
      const v = await sGet(k, true);
      if (v) items.push(v);
    }
    items.sort((a, b) => new Date(b.date) - new Date(a.date));
    setResults(items);
  };
  useEffect(() => { if (tab === "results" && results === null) loadResults(); }, [tab]);

  const saveQ = async (q) => {
    let qs;
    if (q.id == null) {
      q.id = Math.max(0, ...questions.map(x => x.id)) + 1;
      qs = [...questions, q];
    } else qs = questions.map(x => x.id === q.id ? q : x);
    await persistBank(qs);
    setEditing(null); setTab("list");
    notify(`Q${q.id} saqlandi.`);
  };
  const delQ = async (id) => {
    if (!confirm(`Q${id} o'chirilsinmi?`)) return;
    await persistBank(questions.filter(q => q.id !== id));
    notify("Savol o'chirildi.");
  };
  const setStatus = async (id, status) => {
    await persistBank(questions.map(q => q.id === id ? { ...q, status } : q));
  };
  const doImport = async (text) => {
    try {
      const data = JSON.parse(text);
      const arr = Array.isArray(data) ? data : data.questions;
      if (!Array.isArray(arr) || !arr.length) throw new Error("bo'sh");
      for (const q of arr) if (!q.question || !q.options) throw new Error("format");
      if (!confirm(`${arr.length} ta savol import qilinadi va joriy bazani ALMASHTIRADI. Davom etasizmi?`)) return;
      await persistBank(arr);
      notify(`${arr.length} ta savol import qilindi.`);
      setImportTxt("");
    } catch (e) {
      alert("JSON formati noto'g'ri. Eksport qilingan fayl tuzilishidan foydalaning.");
    }
  };

  const reviewQs = questions.filter(q => q.status === "review");

  return (
    <div className="page">
      <h2 className="pg-title"><Shield size={18} /> Admin boshqaruvi</h2>
      <div className="tabs">
        {[["list", "Savollar"], ["edit", editing ? "Tahrirlash" : "Yangi savol"], ["review", `Tekshiruv (${reviewQs.length})`], ["io", "Import / Eksport"], ["results", "Talabalar natijalari"], ["settings", "Sozlamalar"]].map(([id, l]) => (
          <button key={id} className={`tab ${tab === id ? "on" : ""}`} onClick={() => { setTab(id); if (id === "edit" && tab !== "edit") setEditing(null); }}>{l}</button>
        ))}
      </div>

      {tab === "list" && (
        <div className="card">
          <div className="ad-row head"><span>#</span><span>Savol</span><span>Holati</span><span>Javob</span><span>Amallar</span></div>
          <div className="ad-scroll">
            {questions.map(q => (
              <div key={q.id} className="ad-row">
                <span className="qnum">Q{q.id}</span>
                <span className="ad-q">{q.question.slice(0, 90)}{q.question.length > 90 ? "…" : ""}</span>
                <span><StatusBadge status={q.status} /></span>
                <span><b>{q.verified}</b></span>
                <span className="ad-actions">
                  <button className="icon-btn" onClick={() => { setEditing(q); setTab("edit"); }}><Pencil size={14} /></button>
                  <button className="icon-btn danger" onClick={() => delQ(q.id)}><Trash2 size={14} /></button>
                </span>
              </div>
            ))}
          </div>
        </div>
      )}

      {tab === "edit" && (
        <div className="card">
          <QuestionEditor key={editing?.id || "new"} initial={editing} topics={topics} onSave={saveQ} onCancel={() => { setEditing(null); setTab("list"); }} />
        </div>
      )}

      {tab === "review" && (
        <div>
          <p className="muted">Bu savollar AAOIFI standartlari bilan qo'lda solishtirilishi kerak. Tekshirgach “Tasdiqlash” tugmasini bosing.</p>
          {reviewQs.length === 0 ? <Empty icon={CheckCircle2} title="Tekshiruv talab qilinadigan savollar yo'q" /> :
            reviewQs.map(q => (
              <div key={q.id} className="qcard">
                <div className="qcard-head">
                  <div className="qcard-meta"><span className="qnum">Q{q.id}</span><Badge cls="b-topic">{q.topic}</Badge><Badge cls="b-topic">{q.standard || "—"}</Badge></div>
                  <div className="qcard-actions">
                    <button className="btn ghost small" onClick={() => { setEditing(q); setTab("edit"); }}><Pencil size={13} /> Tahrirlash</button>
                    <button className="btn primary small" onClick={() => setStatus(q.id, "verified")}><CheckCircle2 size={13} /> Tasdiqlash</button>
                  </div>
                </div>
                <p className="qtext">{q.question}</p>
                {q.reviewNote && <div className="warn soft"><AlertTriangle size={14} />{q.reviewNote}</div>}
                <div className="muted small">Belgilangan: {q.marked || "—"} · Joriy tasdiqlangan: {q.verified} · Izoh: {q.explanation}</div>
              </div>
            ))}
        </div>
      )}

      {tab === "io" && (
        <div className="two-col">
          <div className="card">
            <h3 className="card-title"><Download size={15} /> Eksport</h3>
            <p className="muted small">Zaxira nusxa oling yoki boshqa tizimga o'tkazing.</p>
            <div className="ed-actions">
              <button className="btn primary" onClick={() => download("aaoifi_savollar.json", JSON.stringify({ questions }, null, 2))}><FileJson size={15} /> JSON eksport</button>
              <button className="btn ghost" onClick={() => download("aaoifi_savollar.csv", toCSV(questions), "text/csv")}><FileSpreadsheet size={15} /> CSV eksport</button>
            </div>
          </div>
          <div className="card">
            <h3 className="card-title"><Upload size={15} /> Import (JSON)</h3>
            <p className="muted small">Eksport qilingan JSON faylni yuklang yoki matnni joylashtiring. Import joriy bazani almashtiradi.</p>
            <input type="file" accept=".json" ref={fileRef} style={{ display: "none" }}
              onChange={e => { const f = e.target.files[0]; if (!f) return; const r = new FileReader(); r.onload = () => doImport(r.result); r.readAsText(f); e.target.value = ""; }} />
            <button className="btn ghost" onClick={() => fileRef.current.click()}><Upload size={15} /> Fayl tanlash</button>
            <textarea rows={5} placeholder='{"questions": [...]}' value={importTxt} onChange={e => setImportTxt(e.target.value)} />
            {importTxt.trim() && <button className="btn primary" onClick={() => doImport(importTxt)}>Matndan import qilish</button>}
          </div>
        </div>
      )}

      {tab === "results" && (
        <div className="card">
          <div className="card-title-row">
            <h3 className="card-title"><Users size={15} /> Talabalar natijalari</h3>
            <button className="btn ghost small" onClick={loadResults}><RotateCcw size={13} /> Yangilash</button>
          </div>
          {results === null ? <div className="loading">Yuklanmoqda…</div> :
            results.length === 0 ? <Empty icon={Users} title="Hozircha natijalar yo'q" sub="Talabalar imtihon topshirganda natijalar shu yerda ko'rinadi." /> :
              <div className="ad-scroll">
                <div className="ad-row head r4"><span>Talaba</span><span>Natija</span><span>Foiz</span><span>Sana</span></div>
                {results.map((r, idx) => (
                  <div key={idx} className="ad-row r4">
                    <span>{r.name}</span>
                    <span>{r.score}/{r.total}</span>
                    <span className={r.pct >= 70 ? "ok-t" : r.pct >= 50 ? "amber-t" : "bad-t"}><b>{r.pct}%</b></span>
                    <span className="muted small">{new Date(r.date).toLocaleString("uz-UZ")}</span>
                  </div>
                ))}
              </div>}
        </div>
      )}

      {tab === "settings" && (
        <div className="card narrow-card">
          <h3 className="card-title"><Settings size={15} /> Xavfsizlik sozlamalari</h3>
          <label className="fld">Yangi admin paroli
            <input type="password" value={newPw} onChange={e => setNewPw(e.target.value)} placeholder="Kamida 6 belgi" />
          </label>
          <button className="btn primary" onClick={() => { changePassword(newPw); setNewPw(""); }}>Parolni yangilash</button>
          <div className="note" style={{ marginTop: 14 }}>
            <AlertTriangle size={15} />
            Bu oddiy parol tizimi demo darajasidagi himoya bo'lib, texnik bilimga ega foydalanuvchidan to'liq himoya qilmaydi. Haqiqiy foydalanuvchilar bilan keng ishlatishdan oldin Firebase Auth yoki Supabase Auth asosidagi to'laqonli autentifikatsiyaga o'tish tavsiya etiladi (savollar bazasi JSON eksporti orqali ko'chiriladi).
          </div>
        </div>
      )}
    </div>
  );
}

/* ================= STYLES ================= */
const CSS = `
@import url('https://fonts.googleapis.com/css2?family=Marcellus&family=Manrope:wght@400;500;600;700;800&display=swap');
* { box-sizing: border-box; margin: 0; }
.app {
  --navy: #0E2A3F; --green: #10473C; --green2: #1A6353;
  --gold: #C9A227; --gold-soft: #EED9A0;
  --bg: #F1F4F3; --surface: #FFFFFF; --ink: #14222E; --muted: #5F6F7A;
  --border: #E1E7E6; --ok: #1E7F5C; --bad: #B3402E; --amber: #A8770E;
  --shadow: 0 1px 3px rgba(14,42,63,.07), 0 6px 20px rgba(14,42,63,.05);
  min-height: 100vh; background: var(--bg); color: var(--ink);
  font-family: 'Manrope', system-ui, sans-serif; font-size: 15px; line-height: 1.55;
  display: flex; flex-direction: column;
}
.app.dark {
  --bg: #0A1620; --surface: #10222E; --ink: #E8EFF1; --muted: #96A9B3;
  --border: #1E3441; --gold-soft: #4a3d14; --navy: #14384F;
  --shadow: 0 1px 3px rgba(0,0,0,.3), 0 8px 24px rgba(0,0,0,.25);
}
button { font-family: inherit; font-size: inherit; cursor: pointer; color: inherit; background: none; border: none; }
input, select, textarea { font-family: inherit; font-size: 14px; color: var(--ink); background: var(--surface);
  border: 1px solid var(--border); border-radius: 10px; padding: 9px 12px; width: 100%; outline: none; }
input:focus, select:focus, textarea:focus { border-color: var(--gold); box-shadow: 0 0 0 3px rgba(201,162,39,.15); }
textarea { resize: vertical; }

/* header */
.hdr { background: linear-gradient(135deg, var(--navy) 0%, var(--green) 100%); color: #F4F7F6; position: sticky; top: 0; z-index: 30;
  background-image: radial-gradient(circle at 85% 20%, rgba(201,162,39,.14), transparent 40%), linear-gradient(135deg, #0E2A3F 0%, #10473C 100%); }
.hdr-inner { display: flex; justify-content: space-between; align-items: center; padding: 14px 20px 8px; max-width: 1100px; margin: 0 auto; width: 100%; }
.brand { display: flex; gap: 11px; align-items: center; cursor: pointer; }
.brand-mark { width: 42px; height: 42px; border-radius: 12px; background: rgba(255,255,255,.06); border: 1px solid rgba(201,162,39,.45);
  display: grid; place-items: center; }
.brand-name { font-family: 'Marcellus', serif; font-size: 19px; letter-spacing: .04em; }
.brand-sub { font-size: 11.5px; opacity: .75; letter-spacing: .02em; }
.hdr-right { display: flex; align-items: center; gap: 8px; }
.hdr .icon-btn { color: #F4F7F6; }
.admin-chip { display: inline-flex; align-items: center; gap: 5px; font-size: 12px; background: rgba(201,162,39,.2);
  border: 1px solid rgba(201,162,39,.55); color: var(--gold-soft); padding: 3px 10px; border-radius: 99px; }
.app.dark .admin-chip { color: #EED9A0; }
.nav { display: flex; gap: 2px; padding: 0 14px 0; max-width: 1100px; margin: 0 auto; width: 100%; overflow-x: auto; }
.nav-btn { display: inline-flex; gap: 6px; align-items: center; color: rgba(244,247,246,.72); padding: 9px 13px;
  border-radius: 10px 10px 0 0; font-weight: 600; font-size: 13.5px; white-space: nowrap; border-bottom: 2px solid transparent; }
.nav-btn:hover { color: #fff; }
.nav-btn.on { color: #fff; border-bottom-color: var(--gold); background: rgba(255,255,255,.05); }

/* layout */
.main { flex: 1; width: 100%; max-width: 1100px; margin: 0 auto; padding: 22px 18px 40px; }
.page { display: flex; flex-direction: column; gap: 16px; }
.page.narrow { max-width: 720px; margin: 0 auto; width: 100%; }
.pg-title { font-family: 'Marcellus', serif; font-size: 24px; font-weight: 400; display: flex; align-items: center; gap: 8px; }
.count { font-family: 'Manrope'; font-size: 13px; color: var(--muted); background: var(--surface); border: 1px solid var(--border);
  padding: 2px 10px; border-radius: 99px; }
.loading { padding: 60px; text-align: center; color: var(--muted); }
.ftr { border-top: 1px solid var(--border); padding: 14px 20px; display: flex; justify-content: space-between; align-items: center;
  font-size: 12.5px; color: var(--muted); max-width: 1100px; margin: 0 auto; width: 100%; flex-wrap: wrap; gap: 8px; }

/* hero */
.hero { position: relative; overflow: hidden; border-radius: 18px; background: linear-gradient(120deg, var(--navy), var(--green) 75%);
  color: #F4F7F6; padding: 34px 30px; box-shadow: var(--shadow); }
.hero h1 { font-family: 'Marcellus', serif; font-weight: 400; font-size: clamp(24px, 4vw, 34px); line-height: 1.2; margin: 8px 0 10px; max-width: 560px; }
.hero p { opacity: .85; max-width: 540px; margin-bottom: 18px; }
.eyebrow { font-size: 12px; letter-spacing: .14em; text-transform: uppercase; color: var(--gold-soft); }
.app.dark .eyebrow { color: #EED9A0; }
.hero-btns { display: flex; gap: 10px; flex-wrap: wrap; }
.hero-pattern { position: absolute; inset: 0; pointer-events: none; opacity: .1;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='80' height='80' viewBox='0 0 80 80'%3E%3Cg fill='none' stroke='%23EED9A0' stroke-width='1'%3E%3Cpath d='M40 8 L49 31 L72 40 L49 49 L40 72 L31 49 L8 40 L31 31 Z'/%3E%3C/g%3E%3C/svg%3E");
  background-size: 80px 80px; }

/* buttons */
.btn { display: inline-flex; align-items: center; gap: 7px; font-weight: 700; font-size: 14px; padding: 9px 16px;
  border-radius: 11px; transition: filter .15s, transform .05s; border: 1px solid transparent; }
.btn:active { transform: translateY(1px); }
.btn:disabled { opacity: .45; cursor: not-allowed; }
.btn.primary { background: var(--green); color: #fff; }
.btn.primary:hover { filter: brightness(1.1); }
.btn.gold { background: var(--gold); color: #23200D; }
.btn.gold:hover { filter: brightness(1.06); }
.btn.ghost { background: var(--surface); border-color: var(--border); color: var(--ink); }
.btn.ghost:hover { border-color: var(--gold); }
.btn.small { font-size: 12.5px; padding: 6px 12px; }
.btn.center { align-self: center; }
.icon-btn { display: inline-grid; place-items: center; width: 32px; height: 32px; border-radius: 9px; color: var(--muted); }
.icon-btn:hover { background: rgba(128,128,128,.12); color: var(--ink); }
.icon-btn.danger:hover { color: var(--bad); }
.link-btn { display: inline-flex; align-items: center; gap: 5px; color: var(--green2); font-weight: 700; font-size: 13.5px; padding: 4px 0; }
.app.dark .link-btn { color: #6BC1A6; }
.link-btn.subtle { color: var(--muted); font-weight: 600; }
.link-btn:hover { text-decoration: underline; }
.gold { color: var(--gold); }

/* cards & stats */
.card { background: var(--surface); border: 1px solid var(--border); border-radius: 16px; padding: 18px; box-shadow: var(--shadow); }
.card-title { font-size: 15px; font-weight: 800; margin-bottom: 12px; display: flex; align-items: center; gap: 7px; }
.card-title-row { display: flex; justify-content: space-between; align-items: center; }
.grid4 { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 12px; }
.stat { display: flex; gap: 12px; align-items: center; background: var(--surface); border: 1px solid var(--border);
  border-radius: 14px; padding: 14px 16px; box-shadow: var(--shadow); }
.stat-icon { width: 38px; height: 38px; border-radius: 10px; display: grid; place-items: center; background: var(--gold-soft); color: var(--green); flex-shrink: 0; }
.app.dark .stat-icon { color: #EED9A0; }
.stat.ok .stat-icon { background: rgba(30,127,92,.14); color: var(--ok); }
.stat.amber .stat-icon { background: rgba(168,119,14,.14); color: var(--amber); }
.stat-value { font-family: 'Marcellus', serif; font-size: 23px; line-height: 1; }
.stat-label { font-size: 12.5px; color: var(--muted); margin-top: 3px; }
.two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
@media (max-width: 760px) { .two-col { grid-template-columns: 1fr; } }
.big { font-family: 'Marcellus', serif; font-size: 22px; margin-right: 4px; }
.prog-row { display: flex; gap: 18px; flex-wrap: wrap; margin: 10px 0; font-size: 13px; color: var(--muted); }
.ok-t { color: var(--ok); } .bad-t { color: var(--bad); } .gold-t { color: var(--gold); } .amber-t { color: var(--amber); }
.bar { height: 8px; background: var(--border); border-radius: 99px; overflow: hidden; margin: 6px 0 4px; }
.bar.thin { height: 5px; }
.bar-fill { height: 100%; background: linear-gradient(90deg, var(--green2), var(--gold)); border-radius: 99px; transition: width .4s; }
.topic-row { display: grid; grid-template-columns: 1fr 90px 30px; align-items: center; gap: 10px; font-size: 13.5px; padding: 5px 0; }
.topic-row .topic-bar { height: 6px; background: var(--border); border-radius: 99px; overflow: hidden; }
.topic-row .topic-bar div { height: 100%; background: var(--green2); border-radius: 99px; }
.note { display: flex; gap: 10px; align-items: flex-start; background: var(--gold-soft); border: 1px solid var(--gold);
  color: var(--ink); border-radius: 13px; padding: 12px 15px; font-size: 13.5px; }
.note svg { flex-shrink: 0; margin-top: 2px; color: var(--amber); }
.muted { color: var(--muted); } .small { font-size: 12.5px; }

/* question card */
.qcard { background: var(--surface); border: 1px solid var(--border); border-radius: 16px; padding: 18px; box-shadow: var(--shadow);
  display: flex; flex-direction: column; gap: 12px; }
.qcard.focus { border-top: 3px solid var(--gold); }
.qcard-head { display: flex; justify-content: space-between; gap: 10px; align-items: flex-start; flex-wrap: wrap; }
.qcard-meta { display: flex; gap: 6px; flex-wrap: wrap; align-items: center; }
.qcard-actions { display: flex; gap: 4px; align-items: center; }
.qnum { font-family: 'Marcellus', serif; font-size: 15px; color: var(--green2); background: var(--gold-soft);
  padding: 2px 9px; border-radius: 8px; }
.app.dark .qnum { color: #EED9A0; }
.badge { font-size: 11px; font-weight: 700; letter-spacing: .03em; padding: 3px 9px; border-radius: 99px; border: 1px solid transparent; }
.b-verified { background: rgba(30,127,92,.12); color: var(--ok); border-color: rgba(30,127,92,.3); }
.b-review { background: rgba(168,119,14,.12); color: var(--amber); border-color: rgba(168,119,14,.35); }
.b-draft { background: rgba(96,111,122,.12); color: var(--muted); border-color: rgba(96,111,122,.3); }
.b-topic { background: rgba(16,71,60,.08); color: var(--green2); border-color: rgba(16,71,60,.22); }
.app.dark .b-topic { color: #6BC1A6; }
.b-diff, .b-type { background: transparent; color: var(--muted); border-color: var(--border); }
.qtext { font-size: 15px; white-space: pre-line; }
.qtext.lg { font-size: 16px; }
.opts { display: flex; flex-direction: column; gap: 8px; }
.opt { display: flex; gap: 11px; align-items: flex-start; text-align: left; padding: 10px 13px; border-radius: 12px;
  border: 1px solid var(--border); background: var(--bg); font-size: 14px; position: relative; }
.opt.sel:not(:disabled):hover { border-color: var(--gold); }
.opt-letter { font-family: 'Marcellus', serif; width: 24px; height: 24px; border-radius: 8px; background: var(--surface);
  border: 1px solid var(--border); display: grid; place-items: center; flex-shrink: 0; font-size: 13px; }
.opt-correct { border-color: var(--ok); background: rgba(30,127,92,.08); }
.opt-correct .opt-letter { border-color: var(--ok); color: var(--ok); }
.opt-wrong { border-color: var(--bad); background: rgba(179,64,46,.08); }
.opt-marked { border-style: dashed; border-color: var(--amber); }
.opt-picked { border-color: var(--gold); background: rgba(201,162,39,.1); }
.opt-picked .opt-letter { border-color: var(--gold); color: var(--gold); }
.opt-ic { margin-left: auto; flex-shrink: 0; margin-top: 2px; }
.opt-ic.ok { color: var(--ok); } .opt-ic.bad { color: var(--bad); }
.warn { display: flex; gap: 8px; align-items: flex-start; font-size: 13px; color: var(--amber);
  background: rgba(168,119,14,.09); border: 1px solid rgba(168,119,14,.3); border-radius: 11px; padding: 9px 12px; }
.warn.soft { color: var(--muted); border-style: dashed; }
.warn svg { flex-shrink: 0; margin-top: 1px; }
.expl { border-left: 3px solid var(--gold); background: var(--bg); border-radius: 0 12px 12px 0; padding: 11px 14px;
  font-size: 13.5px; display: flex; flex-direction: column; gap: 5px; }
.fb { border-radius: 13px; padding: 13px 15px; font-size: 14px; display: block; }
.fb svg { vertical-align: -3px; margin-right: 5px; }
.fb-ok { background: rgba(30,127,92,.1); border: 1px solid rgba(30,127,92,.3); color: var(--ok); }
.fb-bad { background: rgba(179,64,46,.08); border: 1px solid rgba(179,64,46,.28); color: var(--bad); }
.fb-expl { color: var(--ink); margin-top: 8px; font-size: 13.5px; }
.fb-meta { color: var(--muted); margin-top: 6px; font-size: 12.5px; }
.study-nav { display: flex; justify-content: space-between; gap: 8px; flex-wrap: wrap; }
.study-nav.center { justify-content: center; }
.study-top { display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; }
.study-top select { width: auto; }

/* filters */
.filters { display: flex; flex-direction: column; gap: 10px; }
.search-row { display: flex; gap: 9px; align-items: center; }
.search-row svg { color: var(--muted); flex-shrink: 0; }
.search-row input { border: none; padding: 6px 2px; background: transparent; box-shadow: none !important; }
.filter-row { display: flex; gap: 8px; flex-wrap: wrap; }
.filter-row select { width: auto; flex: 1; min-width: 140px; font-size: 13px; }
.chk { display: inline-flex; gap: 6px; align-items: center; font-size: 13px; color: var(--muted); white-space: nowrap; }
.chk input { width: auto; }

/* exam */
.exam-top { display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; }
.timer { display: inline-flex; gap: 6px; align-items: center; font-family: 'Marcellus', serif; font-size: 19px;
  background: var(--surface); border: 1px solid var(--border); padding: 5px 14px; border-radius: 11px; }
.timer.danger-t { color: var(--bad); border-color: var(--bad); }
.chip-row { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 6px; }
.chip { border: 1px solid var(--border); background: var(--surface); padding: 7px 16px; border-radius: 99px; font-weight: 700; font-size: 13.5px; }
.chip.on { background: var(--green); border-color: var(--green); color: #fff; }
.dots { display: flex; gap: 6px; flex-wrap: wrap; }
.dot { width: 32px; height: 32px; border-radius: 9px; border: 1px solid var(--border); background: var(--surface); font-size: 12px; font-weight: 700; color: var(--muted); }
.dot.filled { background: rgba(16,71,60,.14); color: var(--green2); border-color: rgba(16,71,60,.3); }
.app.dark .dot.filled { color: #6BC1A6; }
.dot.cur { border-color: var(--gold); box-shadow: 0 0 0 2px rgba(201,162,39,.3); }
.score-ring { width: 110px; height: 110px; border-radius: 50%; display: grid; place-items: center; margin: 6px auto 12px;
  font-family: 'Marcellus', serif; font-size: 27px; border: 5px solid var(--border); }
.ok-ring { border-color: var(--ok); color: var(--ok); }
.mid-ring { border-color: var(--gold); color: var(--gold); }
.bad-ring { border-color: var(--bad); color: var(--bad); }
.center-txt { text-align: center; }
.center-txt h2 { font-family: 'Marcellus', serif; font-weight: 400; }

/* flashcards */
.fcard { perspective: 1200px; height: 340px; cursor: pointer; }
.fcard-inner { position: relative; width: 100%; height: 100%; transition: transform .5s; transform-style: preserve-3d; }
.fcard.flipped .fcard-inner { transform: rotateY(180deg); }
@media (prefers-reduced-motion: reduce) { .fcard-inner { transition: none; } }
.fcard-face { position: absolute; inset: 0; backface-visibility: hidden; border-radius: 18px; padding: 26px;
  display: flex; flex-direction: column; justify-content: center; gap: 14px; text-align: left; overflow-y: auto; box-shadow: var(--shadow); }
.fcard-face.front { background: var(--surface); border: 1px solid var(--border); border-top: 4px solid var(--green); }
.fcard-face.back { background: linear-gradient(135deg, var(--navy), var(--green)); color: #F2F6F5; transform: rotateY(180deg); }
.fcard-tag { font-size: 11.5px; letter-spacing: .1em; text-transform: uppercase; color: var(--muted); font-weight: 700; }
.fcard-face.back .fcard-tag { color: var(--gold-soft); }
.app.dark .fcard-face.back .fcard-tag { color: #EED9A0; }
.fcard-hint { font-size: 12px; opacity: .6; margin-top: auto; }

/* topics */
.topic-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(255px, 1fr)); gap: 12px; }
.topic-card { display: flex; flex-direction: column; gap: 7px; }
.topic-stats { display: flex; gap: 12px; font-size: 12.5px; flex-wrap: wrap; }

/* glossary */
.gloss { display: flex; flex-direction: column; gap: 5px; padding: 14px 17px; }
.gloss-term { font-family: 'Marcellus', serif; font-size: 17px; color: var(--green2); }
.app.dark .gloss-term { color: #6BC1A6; }
.gloss-uz { font-family: 'Manrope'; font-size: 12.5px; color: var(--gold); margin-left: 6px; font-weight: 700; }
.gloss p { font-size: 13.5px; color: var(--muted); }

/* admin */
.tabs { display: flex; gap: 6px; flex-wrap: wrap; }
.tab { padding: 7px 14px; border-radius: 99px; border: 1px solid var(--border); background: var(--surface); font-weight: 700; font-size: 13px; color: var(--muted); }
.tab.on { background: var(--green); border-color: var(--green); color: #fff; }
.ad-scroll { max-height: 480px; overflow-y: auto; }
.ad-row { display: grid; grid-template-columns: 52px 1fr 130px 50px 76px; gap: 10px; align-items: center;
  padding: 9px 4px; border-bottom: 1px solid var(--border); font-size: 13.5px; }
.ad-row.r4 { grid-template-columns: 1fr 90px 70px 160px; }
.ad-row.head { color: var(--muted); font-size: 12px; text-transform: uppercase; letter-spacing: .05em; position: sticky; top: 0; background: var(--surface); }
.ad-q { overflow: hidden; }
.ad-actions { display: flex; gap: 2px; }
.editor { display: flex; flex-direction: column; gap: 12px; }
.ed-title { font-family: 'Marcellus', serif; font-weight: 400; font-size: 19px; }
.fld { display: flex; flex-direction: column; gap: 5px; font-size: 12.5px; font-weight: 700; color: var(--muted); }
.row2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
@media (max-width: 620px) { .row2 { grid-template-columns: 1fr; } .ad-row { grid-template-columns: 44px 1fr 70px; } .ad-row span:nth-child(4), .ad-row span:nth-child(5) { display:none; } .ad-row .ad-actions { display:flex; } }
.ed-actions { display: flex; gap: 9px; flex-wrap: wrap; }
.narrow-card { max-width: 520px; }

/* modal & toast */
.modal-bg { position: fixed; inset: 0; background: rgba(10,22,32,.55); display: grid; place-items: center; z-index: 50; padding: 18px; }
.modal { background: var(--surface); border-radius: 18px; padding: 24px; width: 100%; max-width: 400px; box-shadow: 0 20px 60px rgba(0,0,0,.3);
  display: flex; flex-direction: column; gap: 13px; }
.modal h3 { font-family: 'Marcellus', serif; font-weight: 400; font-size: 19px; display: flex; align-items: center; gap: 8px; }
.modal-sub { font-size: 13px; color: var(--muted); }
.pw-row { display: flex; gap: 6px; align-items: center; }
.toast { position: fixed; bottom: 22px; left: 50%; transform: translateX(-50%); background: var(--navy); color: #fff;
  padding: 11px 20px; border-radius: 12px; box-shadow: 0 8px 30px rgba(0,0,0,.3); z-index: 60; font-size: 14px; border-left: 3px solid var(--gold); }

/* empty */
.empty { display: flex; flex-direction: column; align-items: center; gap: 8px; padding: 50px 20px; color: var(--muted); text-align: center; }
.empty-title { font-weight: 800; color: var(--ink); }
.empty-sub { font-size: 13px; }

button:focus-visible, input:focus-visible, select:focus-visible { outline: 2px solid var(--gold); outline-offset: 2px; }
`;
