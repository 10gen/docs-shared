The following ``Weather`` and ``Point`` classes model the documents in
the ``sample_weatherdata.data`` collection:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/Densify.snippet.weather-class.cs
   :language: csharp

To use the {+csharp-driver-full+} to add a ``$densify`` stage to an
aggregation pipeline, call the `Densify()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.Densify.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that filters to documents
at coordinates ``[-47.9, 47.6]``, and then adds a document at every
15-minute interval between the two source documents. The code partitions
the documents by the values of their ``Position.Coordinates`` field.

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/Densify.snippet.densify.cs
   :language: csharp
   :copyable: true
   :category: usage example

The previous aggregation stage generates the following highlighted
documents in the collection:

.. code-block:: none
   :emphasize-lines: 2-4
   :copyable: false

   { _id: ObjectId("..."), position: { type: "Point", coordinates: [-47.9, 47.6] }, ts: 1984-03-05T13:00:00Z, ... }
   { position: { coordinates: [-47.9, 47.6] }, ts: 1984-03-05T13:15:00Z }
   { position: { coordinates: [-47.9, 47.6] }, ts: 1984-03-05T13:30:00Z }
   { position: { coordinates: [-47.9, 47.6] }, ts: 1984-03-05T13:45:00Z }
   { _id: ObjectId("..."), position: { type: "Point", coordinates: [-47.9, 47.6] }, ts: 1984-03-05T14:00:00Z, ... }
