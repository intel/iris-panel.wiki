# Requirement - Snapshot Table

At first, this app was designed to be used by release engineers to do the
daily/weekly candidates pickup operation through web UI. And later, another
function of it was suggested, to show this page without 'pickup' operation
buttons to give a snapshot quality overview to managers.

Basically, the main components of this SPA app is a table, and each row is
for one snapshot, which will contain the following information:

 * release id
 * generated images
 * OBS SR integrated
 * Indicators for changes, like numbers of changed packages
 * CATS testing results of each image
 * (optional) Button to pickup it as daily/weekly release candidate

# The Sketch of the Page

  +----------------------------------------------------------------------------------------------------+
  | Tables Headers ...                                                                                 |
  |----------------------------------------------------------------------------------------------------|
  |                                                                                                    |
  |                                             +                                                      |
  |                                             +                                                      |
  |                                                                                                    |
  +----------------------------------------------------------------------------------------------------|
  |        |                  |                | handset-blackbay   | <Comms> <Graphics> <Booting> ... |
  |<daily> | tizen-20121111.1 | <SR123><SR124> |-------------------------------------------------------|
  |        |                  |                | handset-qemu-devel | <Comms> <Graphics> <Booting> ... |
  +----------------------------------------------------------------------------------------------------|
  |                                                                                                    |
  |                                             +                                                      |
  |                                             +                                                      |
  |                                             +                                                      |
  |                                             +                                                      |
  |                                                                                                    |
  +----------------------------------------------------------------------------------------------------+
