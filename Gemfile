source 'https://rubygems.org'

gem 'rails',        '~> 8.0.5.2'
gem 'puma',         '~> 7.2'
gem "sprockets-rails"
gem "dartsass-sprockets"
gem 'uglifier',     '>= 1.3.0'
gem 'coffee-rails', '~> 5.0'
gem 'jquery-rails'
gem 'jbuilder',     '~> 2.5'
gem 'jwt'
gem 'bcrypt',       '~> 3.1.21'
gem 'rotp'

gem 'faker',                   '~> 3.5'
gem 'kaminari'
gem 'bootstrap-sass',          '~> 3.4.1'
gem 'bootstrap_form',          '2.5.3'
gem 'thor',                    '~> 1.0'
gem 'secure_headers',          '~> 7.3'
gem 'chartkick', '~> 3.4'
gem 'jquery-ui-rails'
gem 'rails-jquery-autocomplete'
gem 'js_cookie_rails'
gem 'carrierwave', '~> 2.2.7'
gem 'bootsnap', '>= 1.7.0'
gem 'nokogiri', '~> 1.19.5', force_ruby_platform: true
gem 'concurrent-ruby', '1.3.7'
gem 'ostruct', '0.6.3'
gem "json", "< 3"

group :development, :test do
  gem 'sqlite3', '~> 2.10.2', force_ruby_platform: true
  gem 'byebug', platform: :mri
  gem 'pry'
end

group :test do
  gem 'capybara'
  gem 'selenium-webdriver'
  gem 'minitest', '~> 5.25'
  gem 'minitest-reporters'
  gem 'mocha'
  gem 'timecop'
end

group :development do
  gem 'capistrano',         '3.17', require: false
  gem 'capistrano-rvm',     require: false
  gem 'capistrano-rails',   require: false
  gem 'capistrano-bundler', require: false
  gem 'capistrano3-puma',   require: false
  gem 'web-console',           '>= 3.3.0'
  gem 'listen',                '~> 3.0.5'
end

group :production do
  gem 'pg', '~> 1.5', force_ruby_platform: true
end
