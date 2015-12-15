### Introduction
Providing a way for users to find content is a common problem developers face on a seemingly daily basis. Many modern websites take advantage of open source tools like [Lucene](https://en.wikipedia.org/wiki/Lucene) and [elasticsearch](https://github.com/elastic/elasticsearch) to add powerful search capabilities to their sites.  However, integrating these tools with frameworks like Rails is hard.  SearchKick provides a simpler way to setup and take advantage of all the robustness that ElasticSearch has to offer.


### Prerequisites
- Download and install [Elastic Search](https://www.elastic.co/downloads/elasticsearch)
- (Optional) Setup a [PostgreSQL database](https://www.digitalocean.com/community/tutorials/how-to-setup-ruby-on-rails-with-postgres)

### Setup

Since our goal is to quickly bootstrap this application, let's get started with the Rails app scaffolding!
 
#### Local Setup

The following commands set up your rails folder structure, creates a question migration, and runs the migration to set up the question table in your database.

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
gem 'searchjoy'
```

### Search
#### ElasticSearch Setup

In order to index objects for searching locally, Elasticsearch will need to be installed and running. You can this by running `curl 'http://localhost:9200/?pretty'`. More on that [here](https://www.elastic.co/guide/en/elasticsearch/guide/current/running-elasticsearch.html).

#### Setup Question Model
It's time for the final step in order to implement search functionality. Since the Searchkick gem is already installed in our Rails app, we can add searchkick to the Question model. This will allow Question records to be indexed and searched by Elasticsearch.

```ruby
# app/models/question.rb

class Question < ActiveRecord::Base
  searchkick
end
```

#### Data for Search

Now that we've set up the Elasticsearch server locally and created the database tables, it's time to create some data that we can use to search with Elasticsearch. In many cases, searchable data is created by users. In this case, we just need test data. To create some test data, fire up your console by typing `rails c` in the root directory of your Rails app. Then create the following questions:

```ruby
> Question.create(text: "Is Excella hiring?", answer: "Yes")
> Question.create(text: "What is a good programming language?", answer: "Ruby")
> Question.create(text: "Is the food at Excella good?", answer: "Yes")
```

Now that we've added some data, we can quickly test that the search functionality works in our Rails console:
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

#### Creating views for searching
We can quickly create a view and controller for searching the data we've set up. With a simple webform, POST search terms to a controller action in order to render results. Assuming we post under the key "query", we can execute a simple search using the "search" method on our model.
```ruby
# app/controllers/search_controller.rb

def index
end

def results
  @query = Question.search(params[:query])
end
```
At a minimum, your search form should contain an input and a submit button:
```html+erb
# app/views/search/index.html.erb

<%= form_tag(search_path, method: :get) do %>
  <%= text_field_tag(:query) %>
  <%= submit_tag("Search") %>
<% end %>
```

Now all that's required is a template to enumerate results from the query executed above. To access results from the query object, use `@query.results`.

#### Improving Search Results 
Now that users can search, what if wanted our most popular search results to be ranked higher?  [Searchjoy](https://github.com/ankane/searchjoy) allows our application to automatically track which questions are being chosen more often so we can weight our search results.  This will alter our indexes in ElasticSearch and boost the most relevant results.  

First, add the Searchjoy gem to your Gemfile
```ruby
# Gemfile

gem "searchjoy"
```

Then, run two rake commands to create a migration in order to store search results.
```ruby
rails generate searchjoy:install
rake db:migrate
```

Next just mount the Searchjoy engine in your routes in order to view the dashboard.
```ruby
# config/routes.rb

mount Searchjoy::Engine, at: "admin/searchjoy"
```

Now we just need to tell Searchkick to track our searches. Simply change our search query to:
```ruby
# app/controllers/search_controller.rb

@results = Question.search(params[:query], track: true).results
```

Below is a search for `is`. I will click on the last question to initiate a conversion. I'll repeat this a few times just to convert the lower question a few times.
![search-results-before](https://github.com/excellalabs/nefarious-octo-kumquat/blob/master/before_results.jpg)

Now I we can `rake searchkick:reindex:all` and search for is again. Our results have now changed. The question with the higher conversion rate is now at the top of our results.
![search-results-before](https://github.com/excellalabs/nefarious-octo-kumquat/blob/master/after_results.jpg)


#### Heroku Setup

The first step in setting up Heroku for deployment is creating a new application in your Heroku account. Click the "+" sign on your Heroku dashboard and name your application something unique and choose your deployment region. Any region will work for our purposes. We'll need this application name for deploying. 

Heroku relies on Git for deploying applications. In order to deploy our app, we're going to have to create a git repository on our local machine. In order to accomplish this, make sure git is installed. Assuming homebrew is installed, this is as simple as running `brew install git` (`apt-get install git` on linux) in your local environment. Next, initialize a new repository by running `git init` in the root directory of your rails application. In order to run the deployment command, we'll need to add the Heroku account we created as a git remote (a reference to the copy of the application running on Heroku).

 > We might want to just say git is a prereq

Before we can add your Heroku application as a git remote, the [Heroku Toolbelt](https://toolbelt.heroku.com/) needs to be installed. After the toolbelt is installed, run `heroku git:remote -a app_name_here` in your root rails directory, replacing "app_name_here" with the name of your Heroku app.

Heroku uses something called a Procfile to determine which server technology to deploy along with your rails app. Create a file with the name `Procfile` with the following contents: 
```ruby
web: bundle exec puma -t 5:5 -p ${PORT:-3000} -e ${RACK_ENV:-development}
```

Now add `gem puma` to your Gemfile. [Read more](https://devcenter.heroku.com/articles/getting-started-with-rails4#procfile) about Heroku's procfile configuration scheme.

At this point we can deploy to Heroku with `git push heroku master`. Heroku will automatically provision PostgreSQL in production if your `database.yml` file is set up correctly. However, you still need to migrate your production database. You can accomplish this by running `heroku run rake db:migrate` in your root rails project directory.

Heroku will provide you with a secret token by default, but you'll need to reference that in `secrets.yml` in order for Rails to run. Add the following to your secrets and deploy to Heroku: 

```yaml
production:
  secret_key_base: <%= ENV["SECRET_KEY_BASE"] %>
```
#### Search on Heroku

Lets push what we have so far to heroku with `git push heroku master`. Now lets add our heroku elasticsearch addon and set the proper environment variables.
```ruby
heroku addons:add searchbox:starter
heroku config:add ELASTICSEARCH_URL=`heroku config:get SEARCHBOX_URL`
```
Before we execute a search in our production app, we must index all the questions in production. Assuming we have already migrated our database and added some test data to the questions table, lets run the reindex command on our Question model.
```
heroku run rake searchkick:reindex CLASS=Question
```

#### Deploying to heroku with a nightly cron job to reindex

In order for our search results to improve based on user searches and conversions, we need to continually reindex our data. Heroku provides an add-on called the scheduler for this purpose. We can use the scheduler to run a task on a daily, hourly, or 10-minute interval. There is no limit on the number of times your data can be reindexed. The reindexing interval should be determined based on the needs of the application and it's users. To install the scheduler, run: 
```
heroku addons:create scheduler:standard
```
Open the scheduler application:
```
heroku addons:open scheduler
```
Click "Add a new job", and enter the reindex command above (`heroku run rake searchkick:reindex CLASS=Question`) with an interval of "Daily" to run at midnight (00:00 UTC). Given a reindex command with more complexity, Heroku users can define custom Rake tasks in their rails applications and use the scheduler to execute them.

### Wrap-up

Now your rails application can provide users with search provided by Elasticsearch & Searchkick, continually improve itself with a nightly cron job, and provide the administrator with search analytics via Searchjoy to provide insight into what users are searching.