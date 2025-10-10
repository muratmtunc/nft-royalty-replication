# Replication Package: Resale Royalty in Non-Fungible Token Marketplaces

This repository contains the replication package for:

**"Resale Royalty in Non-Fungible Token Marketplaces: Blessing or Burden for Creators and Platforms?"**

*Authors*: Murat M. Tunc, Hasan Cavusoglu, Zhiqiang (Eric) Zheng  
*Journal*: Information Systems Research (2025)  
*DOI*: [https://doi.org/10.1287/isre.2023.0035](https://doi.org/10.1287/isre.2023.0035)

## Citation

BibTeX

@article{tunc2025resale,
author = {Tunc, Murat M. and Cavusoglu, Hasan and Zheng, Zhiqiang (Eric)},
title = {Resale Royalty in Non-Fungible Token Marketplaces: Blessing or Burden for Creators and Platforms?},
journal = {Information Systems Research},
volume = {36},
number = {3},
pages = {1543-1564},
year = {2025}
}

APA

Tunc, M. M., Cavusoglu, H., & Zheng, Z. (2025). Resale royalty in non-fungible token marketplaces: Blessing or burden for creators and platforms? Information Systems Research, 36(3), 1543-1564.

## Abstract

Non-fungible token (NFT) marketplaces enable users to mint and trade digital assets such as collectibles, trading cards, and digital artwork. Many of these platforms accommodate resale royalties, which return a predetermined percentage of the proceeds from future resales of the digital asset to the creator. While the adoption of resale royalties may seeming beneficial for NFT creators by providing a recurring source of income, it could have unintended consequences on the sales price and liquidity of the underlying NFT, potentially affecting both the platform's commission revenue and creator's short-term return. In this paper, we aim to understand the antecedents and consequences of resale royalties. Specifically, we empirically investigate the impact of minting costs on royalty rates, and subsequently the effects of resale royalties on primary market sales prices and liquidity. Our identification strategy combines a difference-in-differences model that leverages a policy change that eliminated upfront minting fees for creators, and an instrumental variables approach. We find that NFT creators reduce royalty rates when they mint an NFT without incurring minting costs. Furthermore, we observe that higher royalty rates lead to reduced sales prices in the primary market, suggesting the presence of a delayed gratification effect as creators hope for future royalty payments. We also investigate the underlying mechanisms and find that NFT creators who are more confident about future resales tend to lower their primary sale prices but are unable to recoup those losses in the short term, providing evidence of an overconfidence effect. Surprisingly, we find that the presence of resale royalties also negatively affect market liquidity despite reduced sales prices. Our findings offers immediate implications for creators and platforms regarding resale royalty strategies and whether to enforce royalties.

## Data

- **Period**: May 2020 - May 2023  
- **Observations**: 4,777,374 NFTs
- **Format**: Stata .dta files

## Software Requirements

- **Stata**: Version 16.0 or higher
- **Required packages**: 
  ```stata
  ssc install reghdfe
  ssc install estout  
  ssc install ivreghdfe