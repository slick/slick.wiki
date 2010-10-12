h2. Counts

Counting all values of a column:

<pre><code> for(t <- MyTable) yield t.myColumn.count </pre></code>

Counting only distinct values of a column:
<pre><code> for(t <- MyTable) yield t.myColumn.countDistinct</pre></code>

Counting all rows of a query result:
<pre><code> (for(...) yield ...).count </pre></code>

The latter creates unnecessarily complicated queries instead of a plain
COUNT(*) in ScalaQuery 0.9.0. This is fixed in master and will be part
of release 0.9.1. 