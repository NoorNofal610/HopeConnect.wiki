# OverView 
The Emergency & Support Systems module provides real-time crisis response capabilities for HopeConnect, enabling rapid mobilization of resources during humanitarian emergencies in Gaza. It combines fundraising campaigns, donor notifications, and external aid coordination into a unified crisis management platform.
# Emergency Campaigns Table
## Key Fields
`campaign_id (Primary Key):` Unique identifier for each campaign (Long). 

`title:` Brief campaign name (e.g., "Winter Blanket Drive") (String). 

`description:` Detailed purpose and impact statement (String). 

`target_amount:` Financial goal in USD (Double). 

`raised_amount:` Current amount donated (auto-updated) (Double).  

`status:` Campaign state (Enum: ACTIVE, COMPLETED, CANCELLED). 

`start_date:` Automatically set timestamp when campaign starts (LocalDateTime). 

`end_date:` Optional deadline for time-bound campaigns (LocalDateTime). 
# Status Workflow:
![Structure ](https://drive.google.com/uc?export=download&id=1W3FmB3kzAxT0FXWUNu2ngnrv6p4Ov_sq)
#  API Endpoints
1. List all campaigns
**Endpoint :** `GET  /api/campaigns`
2. Filter active campaigns
**Endpoint :** `GET  /api/campaigns/active`
3. Process emergency donation
**Endpoint :** `POST  /api/campaigns/{id}/donate`  
# Notification System
Triggers automated alerts during emergencies:
## Event Types
1. **Campaign Updates.** 

"Heatwave Alert: 80% of water fund target reached!"  

2. **Donor Action Required. **

"Urgent: Medical supplies delayed - approve alternative vendor?"  

3. **System Alerts. **

"New campaign created: Winter Shelter Initiative". 

## Example
when I use this  
### 1.Create Campaign
`{. `

 `"title": " Emergency Campaign 4",  `

  `"description": "This is  campaign.", `

  `"targetAmount": 20000, `

 `"endDate": "2025-09-30T00:00:00". `

`}. `. 

**When I created a campaign, a notification was sent to all donors who are logged in to this campaign.**.  

![Notification ](https://drive.google.com/uc?export=download&id=181Td9FZXJznZh0vBv2aZrp8bVMM-k4OB)

# Security & Validation

## Role Restrictions:  

* Only ADMIN/ORPHANAGE_MANAGER can create campaigns. 

## Data Checks:
* targetAmount must be ≥ 00. 

* endDate must be future-dated if provided. 


    
