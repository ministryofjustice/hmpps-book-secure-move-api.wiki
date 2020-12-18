# Introduction

A number of key domain models within PECS implement a `for_feed` method; this exposes key attributes of each model and is used to build up a daily data feed that is sent to the data hub. Records for inclusion in the feed are selected according to the `updated_at` timestamp with all records modified since the last extract being included.

There are dependencies between models, for example a journey might be updated as part of an overall move. The data feed is designed to send enough data to construct a complete and consistent set of data when run on any given date. With the example of the journey, when the journey is updated then the corresponding move is also included in the generated data feed. Without this approach, the journey price catalog (JPC) import would fail without the corresponding move data being included.

# Touch model

To ensure that parent models are included when their children are updated, we have implemented a “touch model”. This annotates key relationships with `touch: true` so that when e.g. the journey is updated the corresponding move it belongs to also updates its `updated_at` attribute so that the next data extract will include the move. Over time it may be possible to remove this touch model if JPC import is redesigned slightly to cope and report on missing entities (such as a journey sent with an unknown move id). At the time of writing the data hub do not require the touch model and are able to accept partial entities (these are reassembled internally within the data hub to restore integrity).

The touch model works effectively without unduly affecting performance, but does require some care to avoid triggering bulk updates which could potentially cause a cascading update which then potentially overwhelms the data feeds.

# Data migrations

Rails migrations to add new columns do not trigger model callbacks, so would not cause a modification to `updated_at` attributes. Default values may be specified in the migration and these would be applied to all existing rows through a single Postgres query so are safe to execute.

Similarly any data maintenance functions such as rake tasks are safe as long as `update_all` is used to apply bulk changes. Again this skips callbacks to update data without changing the `updated_at` attribute. Particular care is needed when cycling through records individually and applying changes - using methods such as `update_column` or `update_columns` rather than just `update` will avoid callbacks. Further details of these are available in the Rails documentation: https://edgeguides.rubyonrails.org/active_record_callbacks.html#skipping-callbacks

# Versioning

Another area to consider when making large scale data changes is the Papertrail auditing functionality. This again uses Rails callbacks to keep an audit trail of all previous attributes when updating key models. At present all version records are stored in the same `versions` table which is extremely large, running to millions of rows and 10GB of storage. This has had some recent tuning to ensure that changes only to `updated_at` attributes via the touch model described above do not trigger a new version record, but there remains a lot of historic data. A large proportion of this is likely to show changes to only `updated_at` attributes so could potentially be carefully removed but this is difficult with such a large table.

It is possible to avoid creating a new version when working with rake tasks to update data using the same techniques described above, as the Papertrail implementation works via the same callbacks. Alternatively Papertrail can be disabled entirely while running these tasks: https://github.com/paper-trail-gem/paper_trail#2d-turning-papertrail-off
