# Requirement - Change Lifecyle Tracking

For each patch from developers, its lifecycle in Tizen development process can
be summaries as:

        committed
           |
           v
        reviewing -> abandoned
           |
           v
        merged
           |
           v
        submitted -> rejected (or superseded)
           |
           v
        accepted
           |
           v
        included in repo (in image as a property)

And the relationship with commits, SR and snapshots will be:

                                    +----------+
  +--------+        +------+        |Snapshot1 |
  |commit1 +--------|->SR1 |        |----------|
  +--------+        |      |        |          |
  +--------+        |      +------->|Image-A   |
  |commit2 |        |      |        |          |
  |commit3 +--------|->SR2 |        |          |
  |commit4 |        +------+        |Image-B   |
  +--------+                        |          |
                                    +----------+

In the query web page, user can specify the commit-id, SR-id, or release-id,
then the page will show user a visual chart of the relationship and lifecycle
in a direct way.

How to show them in web page, it's still an open, but I believe we can find
a very impressing way to do it with the bleeding html5/css3 technical.
