source "https://rubygems.org"

gem "jekyll", ">= 3.8.5"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.6"
  gem "jekyll-paginate", "~> 1.1.0"
  gem "jekyll-sitemap"
end

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", install_if: -> { Gem.win_platform? || RUBY_ENGINE == "jruby" }

# Native file-change notifications for local development on Windows
gem "wdm", "~> 0.2.0", install_if: Gem.win_platform?

# HTTP server for local previews
gem "webrick", "~> 1.7"
