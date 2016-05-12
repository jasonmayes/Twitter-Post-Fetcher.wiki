This bit of code will save the twitter data object in session storage, and then check for it on each new page load - saving the user time, data, and increasing page loading speed.  If it's not saved in session storage, then it pulls it fresh from twitter.

Modified from Advanced Example #3

    if (!(sessionStorage.tweets)) {

	var config8 = {
	  "id": '345170787868762112',
	  "maxTweets": 10,
	  "dataOnly": true,
	  "customCallback": populateTpl
	};

	twitterFetcher.fetch(config8);
    }
    else {populateTpl(JSON.parse(sessionStorage.tweets), true)}

    function populateTpl(tweets, flag){
      var element = document.getElementById('example8');
      var html = '<ul>';
      for (var i = 0, lgth = tweets.length; i < lgth ; i++) {
        var tweetObject = tweets[i];
        html += '<li>'
          + (tweetObject.image ? '<div class="tweet-img"><img src="'+tweetObject.image+'" /></div>' : '')
          + '<p class="tweet-content">' + tweetObject.tweet + '</p>'
          + '<p class="tweet-infos">Posted on the ' + tweetObject.time + ', by ' + tweetObject.author + '</p>'
          + '<p class="tweet-link"><a href="' + tweetObject.permalinkURL + '">Link</a></p>'
        + '</li>';
      }
    html += '</ul>';
    element.innerHTML = html;
    
    //could also choose to display the element container only when successful
    //of course display on the element would be initially set to 'none'
    //example is jquery
    //$(element).css('display', 'block');
    
    //if flag is not true writes tweets object to session storage for future use
    if (!(flag))	{
  	sessionStorage.tweets = JSON.stringify(tweets);
	//console.log("wrote twitter data");
    }
    }

I'm using a variation of this on my site.  On a users first visit the tweets are fetched and saved in session storage.  I check if the tweets div exists on the page (no need to run the script if not).  If true, then I check for it in local storage first, if not then fetch from twitter.  This will be the only time the user has to fetch the data from twitter during their session.  I also set the number of tweets to show per page.  It saves the last iteration and then starts at the next tweet on a new page load.

    var twDiv = tweets;  //or whatever your div id is
    if ($('#'+ twDiv).length) {
	    if (!(sessionStorage.tweets)) {
		    var config8 = {
		    "id": '730398457983324160',
		    "maxTweets": 20,
		    "dataOnly": true,
		    "customCallback": populateTpl
		    };

		twitterFetcher.fetch(config8);
	    }

	    else {populateTpl(JSON.parse(sessionStorage.tweets), true)}
        }

    function populateTpl(tweets, flag){
	//console.log(tweets);
      var element = document.getElementById(twDiv);
      var html = '<h4>Recent Tweets</h4>';
      html+= '<ul>';
      html+= '<li><div class="tweet-img"><img src="http://pbs.twimg.com/profile_images/529830747033436161/I_CI50iP_bigger.jpeg" /></div></li>';
      //
      if ((flag) && (sessionStorage.twCnt))	{
  	    var i = parseInt(sessionStorage.twCnt);
      }
      else {var i = 0;}
  
	    var num = 4;  //number to iterate/show on page
	    var lngth = tweets.length -1;
	    for (var count = 0; count < num; count++) {
		    var tweetObject = tweets[i];
		    html += '<li>'
		    + (tweetObject.image ? '<div class="tweet-img"><img src="'+tweetObject.image+'" /></div>' : '')
		    + '<p class="tweet-content">' + tweetObject.tweet + '</p>'
		    + '<p class="tweet-infos">Posted on the ' + tweetObject.time + ', by ' + tweetObject.author + '</p>'
		    + '<p class="tweet-link"><a href="' + tweetObject.permalinkURL + '" target="_blank">Link</a></p>'
		    + '</li>';

		    if (i == lngth) {i = 0;}
		    else {i++;}
	    }
	
      html += '</ul>';
      element.innerHTML = html;
      sessionStorage.twCnt = i;
      $('#'+ twDiv).css('display', 'block');
      if (!(flag))	{
  	    sessionStorage.tweets = JSON.stringify(tweets);
	    //console.log("wrote twitter data");
      }
    }