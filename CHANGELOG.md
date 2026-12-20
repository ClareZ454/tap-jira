# Changelog

## Unreleased (ed-2525)
  * Issues: default page size lowered to 10 (configurable via `issues_page_size`) to avoid Jira /search/jql server-side timeouts (500 TimeoutException)
  * Issues: on a 5xx, halve the page size and resume from the `updated` bookmark
  * Issues: use nextPageToken-only pagination; stop sending `startAt`/`validateQuery` to /search/jql
  * Log Jira's response body on HTTP errors
  * Issues: optional `end_date` config bounds the JQL window (`updated < end_date`)

## 1.0.4
  * Updating fields stream schema name

## 1.0.3
  * No changes (had to bump version because of PyPi issues)

## 1.0.2
  * Add field stream

## 1.0.1
  * Move to bmaquet-tap-jira
  * Fix catalog fetching
 
## 1.0.0
  * This is a fork of https://github.com/singer-io/tap-jira v2.0.1.
