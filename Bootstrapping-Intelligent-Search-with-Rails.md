### Introduction
Search is a common problem in web development. Whether it's a personal project or work for a client or employer, searching is the de facto method for finding information in modern web applications. Therefore, knowing how to quickly get a powerful and robust search engine up and running is a way to save some time and heartache on the path to building your next big web app. Below we will discuss some general steps to get a basic application with search functionality up and running.  Rails is a very common web development framework, and as such benefits from a large open source community. We will explore some helpful open source gems. We will use the [SearchKick](https://github.com/ankane/searchkick) to programmatically improve search results for your application's users over time. In the end we will build the scaffolding for an app that learns and continually improves it's search results.

> Providing a way for users to find content is a common problem developers face on a seemingly daily basis.  Whether it's a personal project or work for a client or employer, searching is the de facto method for finding information in modern web applications. The days of running resource heavy like queries against your database is behind us thanks to high performing tools like [Lucene](https://en.wikipedia.org/wiki/Lucene) and [elasticsearch](https://github.com/elastic/elasticsearch) (a restful search engine which runs on top of Lucene). These tools can be seemingly complex to get up and running quickly, and knowing how to quickly get a powerful and robust search engine up and running is a way to save some time and heartache on the path to building your next big web app. Below we will discuss some general steps to get a basic application with search functionality up and running. For this example we will be using Rails and a powerful gem [SearchKick](https://github.com/ankane/searchkick) to manage our elasticsearch indexes and searches for us with extremely minimal effort. We will then utilize another great gem [SearchJoy](https://github.com/ankane/searchjoy) to programmatically improve search results for your application's users over time. Our finished product will be a scaffolded rails application that learns and continually improves it's search results, all in under 10-15 minutes!

If that wasn't enough, we'll also add some search analytics to our fledgling Rails app with the [SearchJoy](https://github.com/ankane/searchjoy) gem. This gem will give us high visibility into what users are searching for low effort.



### Prerequisites
For the purposes of this overview, we will assume that readers have PostgreSQL [installed](https://wiki.postgresql.org/wiki/Detailed_installation_guides) locally. Heroku provides a free tier hosting service for Ruby on Rails, as well as addons with a free tier for running things like PostgreSQL and Elasticserach. Readers should sign up for a Heroku account. Additionally, we will assume Linux or OSX for local development. Some basic Ruby and Rails knowledge is expected, as we won't dive into the nitty gritty of the Rails framework.

### Setup

Since our goal is to quickly bootstrap this application, let's get started with the Rails app scaffolding!
 
#### Local Setup

The following commands set up your rails folder structure, creates a question migration, and runs the migration to set up the question table in your database.

```ruby
rails new search_app 
rails g scaffold Question text:string slug:string blurb:string, answer:string
rake db:migrate 
```

If running the migration gives you an error, that means your PostgreSQL database isn't set up correctly. Add the following configuration (with the associated values in your secrets.yml file) to `database.yml`.

```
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
gem 'searchkick'
gem 'searchjoy'
```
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
### Search
#### ElasticSearch Setup

In order to index objects for searching locally, Elasticsearch will need to be installed and turned on with `brew install elasticsearch`. You can check if Elasticsearch is up and running by opening up a separate terminal window and running `curl 'http://localhost:9200/?pretty'`. More on that [here](https://www.elastic.co/guide/en/elasticsearch/guide/current/running-elasticsearch.html).

#### Data for Search

Now that we've set up the Elasticsearch server locally and created the database tables, it's time to create some data that we can use to search with Elasticsearch. In many cases, searchable data is created by users. In this case, we just need test data. Navigate to the questions view created by the rails scaffolding `localhost:3000/questions`. Create a few questions to search. In our example we created "Is Excella hiring?" [yes](https://www.excella.com/careers) and "What is a good programming language?".


#### Setup Question Model
It's time for the final step in order to implement search functionality. Since the Searchkick gem is already installed in our Rails app, we can add searchkick to the Question model. This will allow Question records to be indexed and searched by Elasticsearch.

```ruby
class Question < ActiveRecord::Base
  searchkick
end
```
Now that Elasticsearch is running (osx: `elasticsearch`, linux: `sudo /etc/init.d/elasticsearch start`) and we've added searchkick to our application model, we can index all records for search with `rake searchkick:reindex:all`. We can quickly test that the search functionality works in our Rails console:

```ruby
rails c
Question.search('what')

 Question Search (93.2ms)  curl http://localhost:9200/questions_development/_search?pretty -d '{"query":{"dis_max":{"queries":[{"match":{"_all":{"query":"what","operator":"and","boost":1,"fuzziness":1,"prefix_length":0,"max_expansions":3,"analyzer":"searchkick_search"}}},{"match":{"_all":{"query":"what","operator":"and","boost":1,"fuzziness":1,"prefix_length":0,"max_expansions":3,"analyzer":"searchkick_search2"}}},{"match":{"_all":{"query":"what","operator":"and","boost":10,"analyzer":"searchkick_search"}}},{"match":{"_all":{"query":"what","operator":"and","boost":10,"analyzer":"searchkick_search2"}}}]}},"size":100000,"from":0,"fields":[]}'
  Question Search (93.2ms)  curl http://localhost:9200/questions_development/_search?pretty -d '{"query":{"dis_max":{"queries":[{"match":{"_all":{"query":"what","operator":"and","boost":1,"fuzziness":1,"prefix_length":0,"max_expansions":3,"analyzer":"searchkick_search"}}},{"match":{"_all":{"query":"what","operator":"and","boost":1,"fuzziness":1,"prefix_length":0,"max_expansions":3,"analyzer":"searchkick_search2"}}},{"match":{"_all":{"query":"what","operator":"and","boost":10,"analyzer":"searchkick_search"}}},{"match":{"_all":{"query":"what","operator":"and","boost":10,"analyzer":"searchkick_search2"}}}]}},"size":100000,"from":0,"fields":[]}'

 => #<Searchkick::Results:0x007fc55f0ab618 @klass=Question (call 'Question.connection' to establish a connection), @response={"took"=>77, "timed_out"=>false, "_shards"=>{"total"=>5, "successful"=>5, "failed"=>0}, "hits"=>{"total"=>1, "max_score"=>0.067124054, "hits"=>[{"_index"=>"questions_development_20150924124506706", "_type"=>"question", "_id"=>"1", "_score"=>0.067124054}]}}, @options={:page=>1, :per_page=>100000, :padding=>0, :load=>true, :includes=>nil, :json=>false}> 
```
So what was that? Searchkick just curl'd our elasticsearch server and returned results!

We can see our results of questions that came back below.
```ruby
2.2.2 :002 > _.results
  Question Load (0.7ms)  SELECT "questions".* FROM "questions" WHERE "questions"."id" = 1
  Question Load (0.7ms)  SELECT "questions".* FROM "questions" WHERE "questions"."id" = 1
 => [#<Question id: 1, text: "What color is the sky?", slug: "what_color_is_the_sky", blurb: nil, answer: nil, created_at: "2015-09-24 16:44:47", updated_at: "2015-09-24 16:44:47">] 
```

#### Creating views for searching
We can quickly create a view and controller for searching the data we've set up. With a simple webform, POST search terms to a controller action in order to render results. Assuming we post under the key "query", we can execute a simple search using the "search" method on our model.
```ruby
def results
  @query = Question.search(params[:query])
end
```
At a minimum, your search form should contain an input and a submit button:
```
<%= form_tag(search_path, method: :get) do %>
  <%= text_field_tag(:query) %>
  <%= submit_tag("Search") %>
<% end %>
```

Now, all that's required is a template to enumerate results from the query executed above. To access results from the query object, use `@query.results`.

#### Tracking searches
Now that we have the ability to search and view search results we can set up conversion analytics with[Search Joy](https://github.com/ankane/searchjoy). This will easily allow us to track which questions are getting chosen more often. We can use this data to automatically have popular questions (questions which are chosen more often in our case) float to the top of our results page.

```ruby
gem "searchjoy"
rails generate searchjoy:install
rake db:migrate

# mount the engine
# routes.rb
mount Searchjoy::Engine, at: "admin/searchjoy"
```

Now we just need to tell searchkick to track our searches. Simply change our search query to `@results = Question.search(params[:query], track: true).results`

Below is a search for `is`. I will click on the last question to initiate a conversion. I'll repeat this a few times just to convert the lower question a few times.
![search-results-before](https://github.com/excellalabs/nefarious-octo-kumquat/blob/master/before_results.jpg)

Now I we can `rake searchkick:reindex:all` and search for is again. Our results have now changed. The question with the higher conversion rate is now at the top of our results.
![search-results-before](https://github.com/excellalabs/nefarious-octo-kumquat/blob/master/after_results.jpg)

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

Now your rails application can provide users with search provided by Elasticsearch & Searchkick, continually improve itself with a nightly cron job, and provide the administrator with search analytics via SearchJoy to provide insight into what users are searching.