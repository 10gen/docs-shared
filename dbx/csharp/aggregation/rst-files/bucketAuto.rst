To use the {+csharp-driver-full+} to add a ``$bucketAuto`` stage to an
aggregation pipeline, call the `BucketAuto()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.BucketAuto.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that evenly distributes
documents into five buckets by the value of their ``Runtime`` field:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Pipelines/BucketAuto/BuildersExamples.snippet.bucket-auto.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/OutputFiles/BucketAutoOutput.txt
      :language: json
      :visible: false

You can use an `AggregateBucketAutoOptions
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.AggregateBucketAutoOptions.html>`__
object to specify a :wikipedia:`preferred number
<Preferred_number>`-based scheme to set boundary values. The following
example performs the same ``$bucketAuto`` operation as the previous
example, but also sets the bucket boundaries at powers of 2:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Pipelines/BucketAuto/BuildersExamples.snippet.bucket-auto-options.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/OutputFiles/BucketAutoOptionsOutput.txt
      :language: json
      :visible: false
