# OverView 
The Emergency & Support Systems module provides real-time crisis response capabilities for HopeConnect, enabling rapid mobilization of resources during humanitarian emergencies in Gaza. It combines fundraising campaigns, donor notifications, and external aid coordination into a unified crisis management platform.
# Emergency Campaigns Table
<head></head>
campaign_id (PK) | Long | Unique campaign identifier
-- | -- | --
title | String | Brief campaign name (e.g., "Winter Blanket Drive")
description | String | Detailed purpose and impact statement
target_amount | Double | Financial goal (USD)
raised_amount | Double | Current donations (auto-updated)
status | Enum | ACTIVE, COMPLETED, or CANCELLED
start_date | LocalDateTime | Campaign launch timestamp (auto-set)
end_date | LocalDateTime | Optional deadline for time-bound campaigns

