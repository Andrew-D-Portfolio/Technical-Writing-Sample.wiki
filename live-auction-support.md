Auctions run every Monday at 8am Edmonton time, except on holidays, and consist of 4 support phases - Before, Immediately Before, During, and After.
- The [Before](#before) phase is usually Friday afternoon, usually at around 3pm.
- The [Immediately Before](#immediately-before) phase starts about 30 minutes before the auction does.
- The [During](#during) phase is the auction itself.
- The [After](#after) phase is immediately after the end of the auction.
- There is also a list of [Common Issues](#common-issues) that will help resolve problems that sometimes arise during auctions.

# BEFORE
1. Log in to <client_website> and log in as the admin account.
2. Go to Auction, then the Setup tab.

[Image Reference Fig. 1]

3. For each of the two lanes, perform "Check not found Images"
    * These checks take a long time and shouldn't be done simultaneously. Allow about a minute each for the two lanes. 
    * If any stock numbers report missing images, record what lane they are in and the stock number (E.x. <Stock_Number>). If the stock number has no images, record "all images missing" otherwise record which particular images are missing (copy/pasting like "Image 1234567890 not found!" is fine).
    * After checking both lanes, forward any missing images to <Client> and they will be able to reupload which fixes most problems.
4. For each lane, check "Pre-Auction Image / Order Checklist."

[Image Reference Fig. 2]

    * Ideally, all cars will will have a green checkmark on the left. Sometimes there will be a red X. The most common cause of this is a missing main image, which will be redundant with the missing images check. It is also possible for a car's data to be missing, in which case the section on the right will say "NO VEHICLE DATA FOUND". Any stock number showing this should also be forwarded to <Client> to fix.
    * Make sure that the number of the last lot matches the total number of cars in auction. For example, if an auction has 102 cars, the final lot should be number 102.
5. Open an incognito tab or another browser and log in as the test bidder account.
6. Go to Auction List and attempt to place a proxy bid on a lot that doesn't already have one.

[Image Reference Fig. 3]

7. Confirm that the proxy bid appears in both the bidder view and the admin view. Then use the database to delete the test proxy bid.
    * Go to the database of the lane of the auction where the test proxy bid was made. Then find that database's proxy_bids table and delete the bid made by the bidder_id of the test account used. The test account generally used for this has the ID 9000. View Database Setup Page for database connection information.
8. Click "Enable Live Audio" and check that the connection for both lanes works.
    * Inspect and look at the console during this step to make sure no errors pop up.

# IMMEDIATELY BEFORE
1. Begin this step no less than 30 minutes before the auction (7:30am Local time)
2. As in the Before step, check Not Found Images and immediately report any missing images to <Client>. Web uploads take time so this step must be done first.
3. Check pre-auction image order checklist.
4. Check Enable Live Audio. **NO NEED TO CHECK PROXY BIDS DURING THIS STEP.**
5. Log in to the Manager account in /manage/login.php and go to Settings in the bottom left.

[Image Reference Fig. 4]

6. Check the Start Auction checkbox and press Save **(This checkbox does not start the actual auction, it changes the text in the auction view to say that the auction is about to start).** Nothing else is needed in this page at this time.

[Image Reference Fig. 5]

7. Log out of the admin account and do not sign back into it until the auction is over. Entering the auction, even accidentally, while logged in as the admin will cause timer issues.
8. Log in as a bidder account, then go to Enter Auction

[Image Reference Fig. 6]

# DURING
1. Right before the auction starts, join the <Client> zoom call. The link to it is pinned in the <Client_message_board>. Here, the client will be in contact and can let you know if they notice problems during the auction.
2. Monitor the auction by joining it as a bidder, but make sure not to place any bids.
3. Click the megaphone icon to listen to the auction audio. 

[Image Reference Fig. 7]

    * Make sure to switch which lane you're listening to regularly in case one auctioneer is fine while the other is having trouble.
4. Sign into Cloudflare and make sure to view <client_website> Go to Analytics & Logs -> Traffic, and set the time to previous 30 minutes. This auto-refreshes and gives an up to date evaluation of the server load.

[Image Reference Fig. 8]

5. Monitor the database by checking the <Client> Database in MySql Workbench, and viewing the Performance dashboard. The graphs will help show if there is an erratic spike in usage that is indicative of a problem. SQL Statements Executed is prone to spiking whenever a new lot goes up, as all of the images are being loaded and such.

[Image Reference Fig. 9]

6. At some point near the end of the auction go back to the Manager account under /manage/login.php and go to Settings, uncheck Start Auction and make sure to change the date to that of the next auction, then save.

# AFTER
1. Go back to Admin -> Setup and check the auction stats for each lane

[Image Reference Fig. 10]

    * There isn't too much to check here. Make sure that every lot appears and that the bids are present. Mostly check that there's no corrupted data. Like in the order checklist, the last lot's number should be the same as the total number of lots.
2. Go to the <Client> database and query `SELECT * from <email_table> order by id desc`
    * The point of this is to make sure that all of the emails for people who won their lot were sent. The is_email_sent column should be 1 for nearly all of the emails. There are always a couple of failures for reasons out of <Client>'s control, such as a user having an invalid email.

# COMMON ISSUES
- Images suddenly disappear from the auction
    - The most likely cause is that a web-upload was done too close to the auction. Web-uploads are when new images are uploaded, and the image processing causes images to blank out for a bit.
        - The fix is generally to have members of the auction refresh the page. The auction views also automatically refresh every 30 seconds.
    - If refreshing the page doesn't work, go to the Media Server cPanel -> File Manager -> Stock Number of at-issue car and confirm that images for it do exist.
    - If the images exist but are not loading, it may be a Cloudflare cache issue. Go to Caching -> Configuration and Purge Everything.

[Image Reference Fig. 11]

- Auctioneer audio drops
    - This is rare, and usually because of a brief interruption in the wifi of the <Client> office.
        - Having the auctioneers drop the call and re-enter will fix it.