To use the {+csharp-driver-full+} to add a ``$bucket`` stage to an
aggregation pipeline, call the `Bucket()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Bucket.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that uses a ``$match``
stage to exclude documents whose ``Runtime`` value falls outside the
bucket boundaries, then groups the remaining documents by ``Runtime``
value, inclusive of the lower boundary and exclusive of the upper
boundary:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Pipelines/Bucket/Bucket.snippet.bucket.cs
   :language: csharp
   :category: usage example

Instead of filtering out documents before the ``$bucket`` stage,
you can pass an
`AggregateBucketOptions <{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.AggregateBucketOptions-1.html>`__
object to the ``Bucket()`` method to specify a default bucket. The
default bucket captures any document whose ``Runtime`` value falls
outside the defined boundaries. The following example performs the
same ``$bucket`` operation as the previous example, but replaces
the ``$match`` stage with a default bucket named ``"Other"``:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Pipelines/Bucket/Bucket.snippet.bucket-options.cs
   :language: csharp
   :category: usage example
