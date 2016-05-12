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
