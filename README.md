# Replication Package: Resale Royalty in Non-Fungible Token Marketplaces

This repository contains the replication package for:

**"Resale Royalty in Non-Fungible Token Marketplaces: Blessing or Burden for Creators and Platforms?"**

*Authors*: Murat M. Tunc, Hasan Cavusoglu, Zhiqiang (Eric) Zheng  
*Journal*: Information Systems Research (2024)  
*DOI*: [https://doi.org/10.1287/isre.2023.0035](https://doi.org/10.1287/isre.2023.0035)

## Citation

@article{tunc2024resale,
  title={Resale Royalty in Non-Fungible Token Marketplaces: Blessing or Burden for Creators and Platforms?},
  author={Tunc, Murat M and Cavusoglu, Hasan and Zheng, Zhiqiang Eric},
  journal={Information Systems Research},
  year={2024},
  publisher={INFORMS},
  doi={10.1287/isre.2023.0035}
}

## Abstract

This study investigates the antecedents and consequences of resale royalties in NFT marketplaces using data from Rarible. We find that creators reduce royalty rates when minting costs are eliminated, higher royalties lead to lower primary market prices, and royalties reduce market liquidity.

## Data

- **Source**: Rarible NFT marketplace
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