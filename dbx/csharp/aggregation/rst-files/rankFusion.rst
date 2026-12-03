To use the {+csharp-driver-full+} to add a ``$rankFusion`` stage to an
aggregation pipeline, call the `RankFusion()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.RankFusion.html>`__
method on a ``PipelineDefinition`` object.

Before running the following example, you must create a MongoDB
Search index named ``default``. Include the following code in your
application to create a search index on the ``movies`` collection:

.. literalinclude:: /includes/driver-examples/csharp/aggregation/BuildersExamples.cs
   :start-after: // start rankFusionIndex
   :end-before: // end rankFusionIndex
   :language: csharp
   :dedent:

The following example creates a pipeline stage that executes two
pipelines, ``searchPlot`` and ``searchGenre``, that perform
:pipeline:`$search` operations by using the ``default`` search index.
The ``$rankFusion`` stage then ranks the search results based on each
``$search`` pipeline's assigned weight and returns the ordered results.
The pipeline includes the ``scoreDetails`` field in the return documents
by enabling the ``ScoreDetails`` option in the ``RankFusionOptions``
instance passed to the ``RankFusion()`` method.

.. literalinclude:: /includes/driver-examples/csharp/aggregation/BuildersExamples.cs
   :start-after: // start rankFusion
   :end-before: // end rankFusion
   :language: csharp
   :dedent:
