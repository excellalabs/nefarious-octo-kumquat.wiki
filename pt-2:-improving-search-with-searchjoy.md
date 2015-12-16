#### Improving Search Results 
Now that users can search, what if wanted our most popular search results to be ranked higher?  [Searchjoy](https://github.com/ankane/searchjoy) allows our application to track what users search for and which search result they ultimately select.  With this information, Searchjoy can improve our search results by altering our indexes in ElasticSearch and boosting the most relevant results.  

First, add the Searchjoy gem to your Gemfile
```ruby
# Gemfile

gem "searchjoy"
```

Then, run two rake commands to create and run a migration in order to store search results.
```ruby
rails generate searchjoy:install
rake db:migrate
```

Now we just need to tell Searchkick to track our searches. Simply change our search query to:
```ruby
# app/controllers/search_controller.rb

@results = Question.search(params[:query], track: true).results
```

There is one last step we need to take care of to convert our searches when a user selects a result to view the question. 
This snippet is just a quick way to demonstrate how you can query Searchjoy and convert a search 
```ruby
 # app/controllers/questions_controller.rb

 before_action :convert_search, only: :show

  def show
    @question = Question.find(params['id'])
  end

  def convert_search
    return if request.referer.blank?
    referer = CGI::parse(request.referer)['query'][0]
    query_to_convert = Searchjoy::Search.where(normalized_query: referer).last
    query_to_convert.convert(@question) unless query_to_convert.nil?
  end
```

Lets update our `Question` model to use this new data. The code below is a quick way to update the information that searchkick uses to index our Question objects and map search terms with the number of times a Question has been clicked on when searching for a specific term.
```ruby
# app/models/question.rb

class Question < ActiveRecord::Base
  searchkick conversions: "conversions"

  def search_data
    attributes.merge( conversions: map_conversions)
  end

  # {"ice cream" => 234, "chocolate" => 67, "cream" => 2}
  # https://github.com/ankane/searchkick#keep-getting-better
  def map_conversions
    results = Searchjoy::Search.where(convertable_id: id)
    results.each_with_object(Hash.new(0)) { |element, result| result[element.query] += 1 }
  end
end

```


Below is a search for `good`. I will click on the last question to initiate a conversion. I'll repeat this a few times just to convert the lower question a few times.
![search-results-before](https://github.com/excellalabs/nefarious-octo-kumquat/blob/master/new_search.png)

Now we can `rake searchkick:reindex:all` and search for is again. Our results have now changed. The question with the higher conversion rate is now at the top of our results!
![search-results-before](https://github.com/excellalabs/nefarious-octo-kumquat/blob/master/new_search_after.png)
