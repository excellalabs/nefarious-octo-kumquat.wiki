### Introduction
Providing a way for users to find content is a common problem developers face on a seemingly daily basis. Many modern websites take advantage of open source tools like [Lucene](https://en.wikipedia.org/wiki/Lucene) and [Elasticsearch](https://github.com/elastic/elasticsearch) to add powerful search capabilities to their sites.  However, integrating these tools with frameworks like Rails is hard.  SearchKick provides a simpler way to setup and take advantage of all the robustness that ElasticSearch has to offer.


### Prerequisites
- Download and install [Elastic Search](https://www.elastic.co/downloads/elasticsearch)
- (Optional) Setup a [PostgreSQL database](https://www.digitalocean.com/community/tutorials/how-to-setup-ruby-on-rails-with-postgres)

### Setup

Since our goal is to quickly bootstrap this application, let's get started with the Rails app scaffolding!
 
#### Local Setup

The following commands set up your rails folder structure, creates a Question model and it's associated migration, and runs the migration in your database.

```ruby
rails new search_app 
rails g scaffold Question text:string slug:string blurb:string, answer:string
rake db:migrate 
```

If running the migration gives you an error, that means your database isn't set up correctly. If you're using PostgreSQL, make sure your database is running and add the following configuration (with the associated values in your secrets.yml file) to `database.yml` in your rails application.

```yaml
# config/database.yml

default: &default
  adapter: postgresql
  encoding: unicode
  pool: 5
  username: <%= Rails.application.secrets[:DATABASE_USERNAME] %>
  password: <%= Rails.application.secrets[:DATABASE_PASSWORD] %>
  host: <%= Rails.application.secrets[:DATABASE_IP] %>
  port: 5432

development:
  <<: *default
  database: simple_search

test:
  <<: *default
  database: simple_search_test

production:
  <<: *default
  database: simple_search_prod

```

Add the following gems to your Gemfile, then run `bundle install`. 

```ruby
# Gemfile

gem 'searchkick'
```

### Search
#### ElasticSearch Setup

In order to index objects for searching locally, Elasticsearch will need to be installed and running. You can test this by running `curl 'http://localhost:9200/?pretty'`. More on that [here](https://www.elastic.co/guide/en/elasticsearch/guide/current/running-elasticsearch.html).

#### Setup Question Model
Now that we have searchkick and Elasticsearch installed its time to tell our `Question` model to use searchkick. This will allow Question records to be indexed and searched by Elasticsearch.

```ruby
# app/models/question.rb

class Question < ActiveRecord::Base
  searchkick
end
```

#### Data for Search
Now that our Question model knows how to interact with searchkick, it's time to create some data that we can use for searching. In many cases, searchable data is created by users. In this case, we just need test data. To create some test data, fire up your console by typing `rails c` in the root directory of your Rails app. Then create the following questions:

```ruby
# Rails Console
> Question.create(text: "Is Excella hiring?", answer: "Yes")
> Question.create(text: "What is a good programming language?", answer: "Ruby")
> Question.create(text: "Is the food at Excella good?", answer: "Yes")
```

Now that we've added some data, we can tell searchkick to index our newly created Question objects.

```ruby
> Question.reindex
```

Once we have an index for our questions, we can quickly test that the search functionality works in our Rails console:
```ruby
> Question.search('good')

  Question Search (16.2ms)  curl http://localhost:9200/questions_development/_search?pretty -d '{"query":{"bool":{"must":{"dis_max":{"queries":[{"match":{"_all":{"query":"good","operator":"and","boost":1,"fuzziness":1,"prefix_length":0,"max_expansions":3,"analyzer":"searchkick_search"}}},{"match":{"_all":{"query":"good","operator":"and","boost":1,"fuzziness":1,"prefix_length":0,"max_expansions":3,"analyzer":"searchkick_search2"}}},{"match":{"_all":{"query":"good","operator":"and","boost":10,"analyzer":"searchkick_search"}}},{"match":{"_all":{"query":"good","operator":"and","boost":10,"analyzer":"searchkick_search2"}}}]}},"should":{"nested":{"path":"conversions","score_mode":"total","query":{"function_score":{"boost_mode":"replace","query":{"match":{"query":"good"}},"field_value_factor":{"field":"count"}}}}}}},"size":100000,"from":0,"fields":[]}'
  Question Search (16.2ms)  curl http://localhost:9200/questions_development/_search?pretty -d '{"query":{"bool":{"must":{"dis_max":{"queries":[{"match":{"_all":{"query":"good","operator":"and","boost":1,"fuzziness":1,"prefix_length":0,"max_expansions":3,"analyzer":"searchkick_search"}}},{"match":{"_all":{"query":"good","operator":"and","boost":1,"fuzziness":1,"prefix_length":0,"max_expansions":3,"analyzer":"searchkick_search2"}}},{"match":{"_all":{"query":"good","operator":"and","boost":10,"analyzer":"searchkick_search"}}},{"match":{"_all":{"query":"good","operator":"and","boost":10,"analyzer":"searchkick_search2"}}}]}},"should":{"nested":{"path":"conversions","score_mode":"total","query":{"function_score":{"boost_mode":"replace","query":{"match":{"query":"good"}},"field_value_factor":{"field":"count"}}}}}}},"size":100000,"from":0,"fields":[]}'
 => #<Searchkick::Results:0x000000026897d0 @klass=Question(id: integer, text: string, slug: string, blurb: string, answer: string, created_at: datetime, updated_at: datetime), @response={"took"=>13, "timed_out"=>false, "_shards"=>{"total"=>5, "successful"=>5, "failed"=>0}, "hits"=>{"total"=>2, "max_score"=>0.03191028, "hits"=>[{"_index"=>"questions_development_20151011160326849", "_type"=>"question", "_id"=>"4", "_score"=>0.03191028}, {"_index"=>"questions_development_20151011160326849", "_type"=>"question", "_id"=>"5", "_score"=>0.03191028}]}}, @options={:page=>1, :per_page=>100000, :padding=>0, :load=>true, :includes=>nil, :json=>false}> 
```
So what was that? Searchkick just curl'd our elasticsearch server and returned results!

We can see our results of questions that came back below.
```ruby
> _.results
  Question Load (0.8ms)  SELECT "questions".* FROM "questions" WHERE "questions"."id" IN (4, 5)
  Question Load (0.8ms)  SELECT "questions".* FROM "questions" WHERE "questions"."id" IN (4, 5)
 => [#<Question id: 4, text: "What is a good programming language?", slug: nil, blurb: nil, answer: "Ruby", created_at: "2015-12-14 01:01:25", updated_at: "2015-12-14 01:01:25">, #<Question id: 5, text: "Is the food at Excella good?", slug: nil, blurb: nil, answer: "Yes", created_at: "2015-12-14 01:01:32", updated_at: "2015-12-14 01:01:32">] 
```

#### Using Searchkick in your application

We can quickly create a view and controller for searching the data we've set up. Below you will find an example of a controller action that utilizes the search method to render the results in a view.  

```ruby
# app/controllers/search_controller.rb

def results
  @query = Question.search(params[:query])
end
```

If you want to display search results in a view, you can access them in a template using `@query.results`.

```html+erb
# app/views/search/results.html.erb

<% @query.results.each do |result| %>
  <div class='result-item'>
    <%= link_to("#{result.text}", question_path(result.id), {data: {search_id:"#{@query.search.id}"}}) %>
  </div>
<% end %>
```

If you are interested in learning more about how this works, check out the [github repository](https://github.com/excellalabs/nefarious-octo-kumquat) for this application. 


#### Search on Heroku

Great work!

If you want to provide users access to this search functionality over the internet, you'll need to deploy your application to a production web server. Heroku provides a popular platform for quick and simple app deployments. Deploying to Heroku can be a quick way to test out this search functionality in a production environment. 

Heroku provides an in-depth guide on setting Rails up for Heroku deployments. You can find that [here](https://devcenter.heroku.com/articles/getting-started-with-rails4).

Once the application has been pushed up to Heroku and deployed, go ahead and add the Heroku Elasticsearch addon and set the proper environment variables. You can type these commands in your app directory, assuming the Heroku toolbelt is already installed.
```ruby
heroku addons:add searchbox:starter
heroku config:add ELASTICSEARCH_URL=`heroku config:get SEARCHBOX_URL`
```

Before we execute a search in our production app, we must index all the questions in production. Assuming we have already migrated our database and added some test data to the questions table, lets run the reindex command on our Question model.
```
heroku run rake searchkick:reindex CLASS=Question
```

For more details, reference the [Searchkick readme](https://github.com/ankane/searchkick#deployment).

#### TIP: Nightly cron job to reindex

In order for our search results to continually improve, it is good practice to frequently reindex search data. Heroku provides an add-on called the scheduler for this purpose. We can use the scheduler to run a task on a daily, hourly, or 10-minute interval. There is no limit on the number of times your data can be reindexed. The reindexing interval should be determined based on the needs of the application and it's users. 

To install the scheduler, run: 
```
heroku addons:create scheduler:standard
```
Open the scheduler application:
```
heroku addons:open scheduler
```
Click "Add a new job", and enter the reindex command above (`heroku run rake searchkick:reindex CLASS=Question`) with an interval of "Daily" to run at midnight (00:00 UTC). Given a reindex command with more complexity, Heroku users can define custom Rake tasks in their rails applications and use the scheduler to execute them.
