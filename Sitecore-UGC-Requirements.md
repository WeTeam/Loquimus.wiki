1. Provides an API for adding, editing, fetching, and deleting UGC items associated with a given content item (e.g. a page in the content tree).
1. Provides API for aggregating values across associated UGC items including count, sum, and average values. (e.g. counting "likes" or average product rating)
1. Allows association of UGC items of various types (templates), and fetching by UGC type.
1. Support for UGC items that contain images or other media items.
1. Massive scaling of UGC items via Item Buckets.
1. Immediate/synchronous availability of UGC item upon add. A UGC item added within an HTTP request should be available for display within the response to the same HTTP request.
1. Adding a UGC item must not result in the clearing of the HTML cache. (This does preclude HTML caching of the UGC content, at least with current HTML cache capabilities.)
1. Allows application of hierarchy or other relationships between UGC items (e.g. threaded conversations).
1. Allows application of workflow to UGC items, utilizing existing Sitecore workflow functionality.
1. Allows a user to see created UGC content on a site, even if it has not been approved yet in workflow (e.g. "pending approval")
1. Allows creation and editing of UGC items by extranet users (including those logged in through Social Connected), as well as by anonymous users (validated via cookie).
1. Deployable in both single-server and staged Sitecore environments.
1. Provide multiple options for submitting UCG back to authoring server (if that's the model we're using) including WCF service, web service, file drop & poll and submission to shared database & poll. Keep in mind many organisations have very different and strict security policies that need to be considered.