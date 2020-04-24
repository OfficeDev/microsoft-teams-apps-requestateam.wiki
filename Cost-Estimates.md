
  
  
  

## Assumptions

  

The estimate below assumes:

  

- 500 users in the tenant

- Logic App run every hour (to create team for all approved request)

- Verify availability hits every time when the user create the request, once per user per team.


  

## [](/wiki/costestimate#sku-recommendations)SKU recommendations

  

The recommended SKUs for a production environment are:

  

- Logic App  

- API Connections
- Automation Account
- Azure Run book
  

## [](/wiki/costestimate#estimated-load)Estimated load

  

**Number of Create Team requests**: 500 users * 1 request/user/month = 500 request/month

  

**Data storage**: 1 GB max

  

**Table data operations**:

  

- Configuration

- (4 reads/request * 500 request)= 2000 reads
- (1 write/update* 500 request) = 500 writes

  

## [](/wiki/costestimate#estimated-cost)Estimated cost

  

**IMPORTANT:** This is only an estimate, based on the assumptions above. Your actual costs may vary.

  

Prices were taken from the [Azure Pricing Overview](https://azure.microsoft.com/en-us/pricing/) on 15 August 2019, for the West US 2 region.

  

Use the [Azure Pricing Calculator](https://azure.com/e/4ce8461223f440cf93db7760868fabcf) to model different service tiers and usage patterns.

  
  

| Resource | Tier | Load | Price|
|---|---|---|---|
|Logic App|||$0.001/Execution |
|4 API connections||5GB|$15.32/hour|
|Automation account and runbook|||$0.002/minute|