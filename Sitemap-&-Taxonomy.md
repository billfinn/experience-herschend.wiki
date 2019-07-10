## Sitemap and Taxonomy Display

Each site added to Cookbook has an ID. Sitemap and taxonomy tree displays use the ID of a site to correctly find the data for each sitemap and taxonomy. Currently, the queries for each site need to be configured manually. 

Each site should be set up to receive a sitemap and taxonomy.

config/routes.rb
app/models/page.rb
app/controllers/tree_controller.rb
app/assets/javascripts/tree.js
