The quality of the data associated with our moves depends on what our suppliers send us. At the moment, it's difficult for suppliers to correct data once it's been sent to us, [and we've recorded our options on how to improve this](https://docs.google.com/document/d/1N_pnERrCRVSXrrm1ftmgSY1V_09W6tZjS6CjKYuhfcM/edit#heading=h.4typkgbjvegr). In the mean time, we have to occasionally import data from the suppliers.

## Importing data

There are a number of Rake tasks in the API for importing CSV files from suppliers which corrects the data in our database, where the suppliers can't correct this themselves.

### Running the import

1. Check the CSV files provided by the suppliers match the format expected. It can be helpful to use [dos2unix](https://linux.die.net/man/1/dos2unix) to ensure it's in a unix line endings format.
2. Copy the file on to a pod using [kubectl cp](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#cp).
3. Import the data by using `bundle exec rake import:...:...[filename.csv]`

### List of tasks

**[📝 &nbsp;Code](https://github.com/ministryofjustice/hmpps-book-secure-move-api/blob/main/lib/tasks/import.rake)**

To see what format the import tasks expect you can look at the file linked above.

<dl>
  <dt>import:cancel_or_reject_journeys:serco</dt>
  <dd>Cancels or rejects any journeys which have been left in progress.</dd>
  <dt>import:delete_events:serco</dt>
  <dd>Removes any events from the database. (Note that this is not reversible)</dd>
  <dt>import:events_incorrect_occurred_at:serco</dt>
  <dd>Fixes the occurred at date for any events.</dd>
  <dt>import:journeys_missing_vehicle:serco</dt>
  <dd>Sets vehicle information on any journeys missing that.</dd>
  <dt>import:journeys_without_ending_state:serco</dt>
  <dd>Sets the state of journeys with an ending event but in the wrong state.</dd>
  <dt>import:missing_journey_ending_events:serco</dt>
  <dd>Adds a final ending event to journeys which are missing one.</dd>
  <dt>import:missing_journey_start_events:serco</dt>
  <dd>Adds a start event to journeys which are missing one and updates the state.</dd>
  <dt>import:missing_move_ending_events:serco</dt>
  <dd>Adds a final ending event to moves which are missing one.</dd>
  <dt>import:missing_move_start_events:serco</dt>
  <dd>Adds a start event to moves which are missing one and updates the state.</dd>
  <dt>import:moves_without_ending_state:serco</dt>
  <dd>Sets the state of moves with an ending event but in the wrong state.</dd>
  <dt>import:moves_without_to_location:serco</dt>
  <dd>Sets the destination location on moves which are missing one.</dd>
</dl>
