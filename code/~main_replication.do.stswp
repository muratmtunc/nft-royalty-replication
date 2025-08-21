********************************************************************************
* REPLICATION CODE FOR:
* "Resale Royalty in Non-Fungible Token Marketplaces: 
*  Blessing or Burden for Creators and Platforms?"
*
* Authors: Murat M. Tunc, Hasan Cavusoglu, Zhiqiang (Eric) Zheng
* Journal: Information Systems Research (2024)
* DOI: https://doi.org/10.1287/isre.2023.0035
*
* This file replicates all main tables from the paper analyzing the impact
* of resale royalties in NFT marketplaces
*
* DATA REQUIREMENTS:
* - table_3.dta through table_14.dta (provided separately)
*
* STATA REQUIREMENTS:
* - Stata 16.0 or higher
* - Required packages: reghdfe, estout, ivreghdfe
* - Install with: ssc install reghdfe; ssc install estout; ssc install ivreghdfe
*

* TABLE ORGANIZATION:
* - Tables 3-4:  Antecedents of royalty rates (minting costs, sunk cost fallacy)
* - Tables 5-7:  Consequences for prices and market liquidity  
* - Tables 8-11: Robustness checks (DiD, IV, additional controls)
* - Tables 12-14: Mechanisms (long-term revenue, overconfidence, tax effects)
*
* LAST UPDATED: 21.08.2025
********************************************************************************

* Set global options
clear all
set more off
set matsize 5000
capture log close

* Uncomment and modify path as needed:
* cd "YOUR_DATA_PATH_HERE"

********************************************************************************

*                         TABLE 3 - REPLICATION                 *
*****************************************************************************
clear all
use table_3, clear
est clear

* FULL SAMPLE
* Basic model: royalty on lazy minting with creator and time FE
qui reghdfe ln_royalty lazy_minted, a(creator created_date) clus(creator)
eststo model1

* Extended model: add GIF control and collection FE
qui reghdfe ln_royalty lazy_minted gif, a(creator collection created_date) clus(creator)
eststo model2

* 12 MONTH WINDOW AROUND POLICY CHANGE
* Restrict to 12 months before/after lazy minting introduction
drop if created_date >= 22752  // After 12 months
drop if created_date <= 22392  // Before 12 months

* Re-estimate models on restricted sample
qui reghdfe ln_royalty lazy_minted, a(creator created_date) clus(creator)
eststo model3

qui reghdfe ln_royalty lazy_minted gif, a(creator collection created_date) clus(creator)
eststo model4

esttab, se stats(N r2_a) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************

*                         TABLE 4 - REPLICATION                 *
*****************************************************************************
clear all
use table_4, clear
est clear

* SUNK COST FALLACY: Effect of other NFT minting costs on focal NFT royalty
* Test different time windows for sunk cost effect

* 1-day window: minting costs from previous day
qui reghdfe royalty ln_1d_mint_fee gif, absorb(creator collection created_date) clus(creator)
eststo model1

* 3-day window: minting costs from previous 3 days
qui reghdfe royalty ln_3d_mint_fee gif, absorb(creator collection created_date) clus(creator)
eststo model2

* 7-day window: minting costs from previous 7 days
qui reghdfe royalty ln_7d_mint_fee gif, absorb(creator collection created_date) clus(creator)
eststo model3

* 15-day window: minting costs from previous 15 days
qui reghdfe royalty ln_15d_mint_fee gif, absorb(creator collection created_date) clus(creator)
eststo model4

esttab, se stats(N r2_a) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************

*                         TABLE 5 - REPLICATION                 *
*****************************************************************************
clear all
use table_5, clear
est clear

* PRIMARY MARKET SALES: Effect of royalty on sales prices

* Basic model with creator, mint date, and sale date FE
qui reghdfe ln_Price_ETH ln_royalty lazy, a(creator mint_date sale_date) vce(cluster creator)
eststo model1

* Add GIF control
qui reghdfe ln_Price_ETH ln_royalty lazy gif , a(creator mint_date sale_date) vce(cluster creator)
eststo model2

* Add collection FE for additional control
qui reghdfe ln_Price_ETH ln_royalty lazy gif, a(creator collection mint_date sale_date) vce(cluster creator)
eststo model3

esttab, se stats(N r2_a) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************

*                         TABLE 6 - REPLICATION                 *
*****************************************************************************
clear all
use table_6, clear
est clear

* MARKET LIQUIDITY: Logistic regression for listing success
* Panel setup for conditional logit with seller FE
xtset sellerFE

* Basic model: success on royalty and price
xtlogit listing_is_successful ln_royalty log_price, fe 
eststo model1

* Add GIF control
xtlogit listing_is_successful ln_royalty log_price gif , fe
eststo model2

* Same models but report odds ratios instead of coefficients
xtlogit listing_is_successful ln_royalty log_price, fe or
eststo model3

xtlogit listing_is_successful ln_royalty log_price gif , fe or
eststo model4

esttab, se stats(N) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************

*                         TABLE 7 - REPLICATION                 *
*****************************************************************************
clear all
use table_7, clear
est clear

* SURVIVAL ANALYSIS: Time to sale duration modeling
* Setup survival data: time variable, ID, failure event
stset log_time, id(tokenid) failure(listing_is_successful==1) 

* Cox proportional hazard model with seller strata
stcox ln_royalty log_price, strata(seller) vce(cluster tokenid) 
eststo model1

* Add lazy minting and GIF controls
stset log_time, id(tokenid) failure(listing_is_successful==1) 
stcox ln_royalty log_price lazy gif, strata(seller) vce(cluster tokenid) 
eststo model2

* Report coefficients for columns (1) and (2)
esttab, se stats(N ll) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
* Report hazard ratios for columns (3) and (4)
esttab, eform se stats(N ll) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************

*                         TABLE 8 - REPLICATION                 *
*****************************************************************************
clear all
use table_8_column_1_2_4, clear
est clear

* DIFFERENCE-IN-DIFFERENCES ROBUSTNESS CHECKS

* Basic DiD: creator and time FE
qui reghdfe ln_royalty lazy_minted gif_dummy, a(creator created_date) clus(creator)
eststo model1

* Add collection FE
qui reghdfe ln_royalty lazy_minted gif_dummy, a(creator collection created_date) clus(creator)
eststo model2

* Matched sample analysis (CEM = Coarsened Exact Matching)
keep if cem == 1
qui reghdfe ln_royalty lazy_minted gif_dummy, a(creator created_date) clus(creator)
eststo model4

* Different specification with post-treatment indicator
use table_8_column_3, clear
qui reghdfe ln_royalty lazy_minted gif_dummy, a(creator post) clus(creator)
eststo model3

esttab model1 model2 model3 model4, se stats(N) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************

*                         TABLE 9 - REPLICATION                 *
*****************************************************************************
clear all
use table_9, clear
est clear

* INSTRUMENTAL VARIABLES ANALYSIS

* IV regression for ETH prices
qui ivreghdfe ln_Price_ETH  (ln_royalty = ln_royalty_IV), absorb(collection created_date event_date) vce(cluster tokenid) first
eststo model1

* Add controls for lazy minting and GIF
qui ivreghdfe ln_Price_ETH lazy gif (ln_royalty = ln_royalty_IV),  absorb(collection created_date event_date) vce(cluster tokenid) first
eststo model2

* Same analysis but for USD prices
qui ivreghdfe ln_Price_USD  (ln_royalty = ln_royalty_IV), absorb(collection created_date event_date) vce(cluster tokenid) first
eststo model3

qui ivreghdfe ln_Price_USD lazy gif (ln_royalty = ln_royalty_IV),  absorb(collection created_date event_date) vce(cluster tokenid) first
eststo model4

esttab, se stats(N cdf) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************

*                         TABLE 10 - REPLICATION                 *
*****************************************************************************
clear all
use table_10_columns_1_2, clear
est clear

* ROBUSTNESS: Additional controls for platform and NFT characteristics

* Control for marketplace platforms where NFT was sold
qui reghdfe ln_Price_ETH ln_royalty lazy gif opensea looksrare x2y2, a(creator created_date event_date) vce(cluster creator)
eststo model1

* Control for bid vs. listing sales initiation
qui reghdfe ln_Price_ETH ln_royalty lazy gif bid, a(creator created_date event_date) vce(cluster creator)
eststo model2

use table_10_columns_3_4, clear

* Additional NFT characteristics (size, likes, unlockable content)
qui reghdfe ln_Price_ETH ln_royalty lazy gif ln_width ln_height ln_likes unlockable, a(creator created_date event_date) vce(cluster creator)
eststo model3

* Full model with all controls
qui reghdfe ln_Price_ETH ln_royalty lazy gif ln_width ln_height ln_likes unlockable bid opensea looksrare x2y2, a(creator  created_date event_date) vce(cluster creator)
eststo model4

esttab, se stats(N r2_a) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************

*                         TABLE 11 - REPLICATION                 *
*****************************************************************************
clear all
use table_11, clear
est clear

* GRANULAR MINTING FEES: Robustness check with continuous fee measures

* Minting fee in ETH
qui reghdfe ln_royalty ln_mint_fee gif, absorb(creator collection created_date) clus(creator)
eststo model1

* Minting fee in USD
qui reghdfe ln_royalty ln_minting_fee_USD gif, absorb(creator collection created_date) clus(creator)
eststo model2

esttab, se stats(N r2_a) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************

*                         TABLE 12 - REPLICATION                 *
*****************************************************************************
clear all
use table_12, clear
est clear

* LONG-TERM CREATOR REVENUE: Primary sale price + royalty commissions over time

* 1-month window: total revenue within 30 days of first sale
drop if day_diff > 30
sort id
quietly by id: egen total_ETH = total(royalty_premium_ETH)  // Sum royalties per NFT
gen ln_total_ETH = log(total_ETH + 1)
drop if dup > 1                    // Keep one obs per NFT
drop if dup == 0 & is_seller_creator == 0  // Only creator sales

qui reghdfe ln_total_ETH ln_royalty gif lazy, absorb(creator collection created_date first_sale_date) vce(cluster creator)
eststo model1

* 6 months window
use table_12, clear
drop if day_diff > 180
sort id
quietly by id: egen total_ETH = total(royalty_premium_ETH)
gen ln_total_ETH = log(total_ETH + 1)
drop if dup > 1 
drop if dup == 0 & is_seller_creator == 0

qui reghdfe ln_total_ETH ln_royalty gif lazy, absorb(creator collection created_date first_sale_date) vce(cluster creator)
eststo model2

* 1 year window
use table_12, clear
drop if day_diff > 360
sort id
quietly by id: egen total_ETH = total(royalty_premium_ETH)
gen ln_total_ETH = log(total_ETH + 1)
drop if dup > 1 
drop if dup == 0 & is_seller_creator == 0

qui reghdfe ln_total_ETH ln_royalty gif lazy, absorb(creator collection created_date first_sale_date) vce(cluster creator)
eststo model3

* 2 years window
use table_12, clear
drop if day_diff > 720
sort id
quietly by id: egen total_ETH = total(royalty_premium_ETH)
gen ln_total_ETH = log(total_ETH + 1)
drop if dup > 1 
drop if dup == 0 & is_seller_creator == 0

qui reghdfe ln_total_ETH ln_royalty gif lazy, absorb(creator collection created_date first_sale_date) vce(cluster creator)
eststo model4

* 3 years window
use table_12, clear
drop if day_diff > 1080
sort id
quietly by id: egen total_ETH = total(royalty_premium_ETH)
gen ln_total_ETH = log(total_ETH + 1)
drop if dup > 1 
drop if dup == 0 & is_seller_creator == 0

qui reghdfe ln_total_ETH ln_royalty gif lazy, absorb(creator collection created_date first_sale_date) vce(cluster creator)
eststo model5

* 4 years window
use table_12, clear
drop if day_diff > 1440
sort id
quietly by id: egen total_ETH = total(royalty_premium_ETH)
gen ln_total_ETH = log(total_ETH + 1)
drop if dup > 1 
drop if dup == 0 & is_seller_creator == 0

qui reghdfe ln_total_ETH ln_royalty gif lazy, absorb(creator collection created_date first_sale_date) vce(cluster creator)
eststo model6

esttab, se stats(N r2_a) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************

*                         TABLE 13 - REPLICATION                 *
*****************************************************************************
clear all
use table_13_columns_1_2, clear
est clear

* OVERCONFIDENCE MECHANISM: Split sample by creator confidence proxies

* Split by follower count (confidence proxy)
gen high_followers = (Followers_CumSum >= 50)  // Above median followers

* Low confidence creators (few followers)
qui reghdfe ln_Price_ETH ln_royalty lazy gif if high_followers == 0, a(creator collection created_date event_date) vce(cluster creator)
eststo model1

* High confidence creators (many followers)
qui reghdfe ln_Price_ETH ln_royalty lazy gif if high_followers == 1, a(creator collection created_date event_date) vce(cluster creator)
eststo model2

* Split by sales history (alternative confidence proxy)
use table_13_columns_3_4, clear

gen high_sales = (Sales_CumSum >= 5)  // Above median past sales

* Low confidence creators (few past sales)
qui reghdfe ln_Price_ETH ln_royalty lazy gif if high_sales == 0, a(creator collection created_date event_date) vce(cluster creator)
eststo model3

* High confidence creators (many past sales)
qui reghdfe ln_Price_ETH ln_royalty lazy gif if high_sales == 1, a(creator collection created_date event_date) vce(cluster creator)
eststo model4

esttab, se stats(N r2_a) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************

*                         TABLE 14 - REPLICATION                 *
*****************************************************************************
clear all
use table_14, clear
est clear

* HIGH-TAX EFFECT TEST: Interaction between royalty and intention to resell

* Interaction model: royalty * high_tax (intention to resell)
qui reghdfe ln_Price_ETH c.ln_royalty##1.high_tax gif lazy, a(creator collection created_date event_date) vce(cluster creator)
eststo model1

esttab, se stats(N r2_a) b(%9.3g) se(%9.3g) star(* .10 ** .05 *** .01) noconstant
*****************************************************************************