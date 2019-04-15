<h1> Data </h1>
<p>We accessed a Kaggle competition [Google Analytics Customer Revenue Prediction] (https://www.kaggle.com/c/ga-customer-revenue-prediction) database which was set up to train machine learning models for predicting all customers' revenue in the future. The data was collected from </p>

<h2> Data Fields</h2>
<p>

* fullVisitorId- A unique identifier for each user of the Google Merchandise Store.  
* channelGrouping - The channel via which the user came to the Store.  
* date - The date on which the user visited the Store.  
* device - The specifications for the device used to access the Store.
* geoNetwork - This section contains information about the geography of the user.
* socialEngagementType - Engagement type, either "Socially Engaged" or "Not Socially Engaged".
* totals - This is a nested column that contains high-level aggregate values across the session.
* trafficSource - This section contains information about the Traffic Source from which the session originated.
* visitId - An identifier for this session. This is part of the value usually stored as the _utmb cookie. This is only unique to the user.
* visitNumber - The session number for this user. If this is the first session, then this is set to 1.
* visitStartTime - The timestamp (expressed as POSIX time).
* hits - This row and nested fields are populated for any and all types of hits. Provides a record of all page visits.
* customDimensions - This section contains any user-level or session-level custom dimensions that are set for a session. This is a repeated field and has an entry for each dimension that is set. </p>