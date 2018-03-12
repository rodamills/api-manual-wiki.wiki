This API is protected by copyright laws and is provided free of charge only to our players, partners and affiliates.

The use of this free resource is subject to our _Fair Use Policy_ which is set out below.

Use of the API constitutes your agreement to this policy. You understand and agree that at our sole discretion, and without prior notice, we may block access to our site if we believe that your use of our site has violated or is inconsistent with this _Fair Use Policy_.

We may at any time, and at our sole discretion, modify this _Fair Use Policy_, with or without prior notice. Any such modification will be effective immediately upon public posting. Your continued use of our APIs and this site following such modification constitutes your acceptance of the modified terms in this _Fair Use Policy_.

 

**Fair usage**

The API is provided to players to facilitate wagering and may not be used for data gathering, scraping or for any other purpose. The API usage must be proportionate to wagering activities as determined on a case-by-case basis by Pinnacle.


Unless explicitly agreed in writing by Pinnacle, the commercial usage of the API will lead to the permanent suspension of your access.

You will not attempt, nor encourage others to:
- interfere with, disrupt, or disable any API features;
- use the API for commercial purposes without a written agreement with Pinnacle;
- sell, rent, lease, sub-license, redistribute, or syndicate the API to any third party without prior written approval from Pinnacle.

The following limitations must be observed per sport:

- Requests made for the `/fixtures` and `/odds` operation _without_ the `since` parameter must be restricted to once every 60 seconds;
- Requests made for the `/fixtures` and `/odds` operation _with_ the `since` parameter must be restricted to once every 5 seconds.

 

**Best practice**

Please use a delta `/fixtures` and `/odds` calls (with the `since` parameter) instead of a snapshot `/fixtures` and `/odds` calls (without `since` parameter).