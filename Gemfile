# frozen_string_literal: true

source 'https://rubygems.org'

gemspec

group :development, :test do
  gem 'base64' # rubocop 0.x requires base64, which is no longer a default gem since Ruby 3.4
  gem 'ostruct' # rake 12 and rubocop 0.x require it, but it is not a default gem since Ruby 4.0
  gem 'rake', '~> 12.0'
  gem 'rspec', '~> 3.2'
  gem 'rubocop', '~> 0.52'
  gem 'timecop', '~> 0.7'
end

group :development do
  gem 'pry', '~> 0.10'
end
