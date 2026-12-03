A collection named ``employees`` has the following documents:

.. code-block:: javascript

   { _id: 1, name: "Dev" },
   { _id: 2, name: "Eliot", reportsTo: "Dev" },
   { _id: 3, name: "Ron", reportsTo: "Eliot" },
   { _id: 4, name: "Andrew", reportsTo: "Eliot" },
   { _id: 5, name: "Asya", reportsTo: "Ron" },
   { _id: 6, name: "Dan", reportsTo: "Andrew" }

The following ``Employee`` class models documents in the ``employees``
collection:

.. literalinclude:: /code-examples/tested/csharp/driver/Aggregation/Builders/GraphLookup.snippet.employee-class.cs
   :language: csharp

To use the {+csharp-driver-full+} to add a ``$graphLookup`` stage to an
aggregation pipeline, call the `GraphLookup()
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.PipelineStageDefinitionBuilder.GraphLookup.html>`__
method on a ``PipelineDefinition`` object.

The following example creates a pipeline stage that recursively matches
on the ``ReportsTo`` and ``Name`` fields in the ``employees``
collection, returning the reporting hierarchy for each person:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/GraphLookup.snippet.graph-lookup-basic.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/GraphLookupBasicOutput.txt
      :visible: false
      :language: json

You can use an `AggregateGraphLookupOptions
<{+csharp-api-docs+}/MongoDB.Driver/MongoDB.Driver.AggregateGraphLookupOptions-3.html>`__
object to specify the depth to recurse and the name of the depth
field. The following code example performs the same
``$graphLookup`` operation as the previous example, but specifies
a maximum recursion depth of ``1``:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/GraphLookup.snippet.graph-lookup-depth.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/GraphLookupDepthOutput.txt
      :visible: false
      :language: json

You can also use an ``AggregateGraphLookupOptions`` object to
specify a filter that documents must match in order for MongoDB to
include them in your search. The following code example performs
the same ``$graphLookup`` operation as the previous examples, but
includes only ``Employee`` documents where the ``Hobbies`` field
contains ``"golf"``:

.. io-code-block::
   :copyable: true

   .. input:: /code-examples/tested/csharp/driver/Aggregation/Builders/GraphLookup.snippet.graph-lookup-match.cs
      :language: csharp
      :category: usage example

   .. output:: /code-examples/tested/csharp/driver/Aggregation/Builders/OutputFiles/GraphLookupMatchOutput.txt
      :visible: false
      :language: json
