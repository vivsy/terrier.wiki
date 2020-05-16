# Cost Model & Statistics: Design Document

## Overview
Our project was to work on building the infrastructure for statistics collection via the ANALYZE statement, as well as building a new cost model that utilizes these statistics for relatively accurate cost calculations.

## Scope
### For the cost model, the following files were created/revised:
src/include/optimizer/cost_model/initial_cost_model.h
src/include/optimizer/cost_model/cost_model.h
src/include/optimizer/statistics/stats_storage.h
src/include/optimizer/statistics/column_stats.h
src/optimizer/optimizer_task.cpp
src/optimizer/group.cpp
test/optimizer/cost_model_test.cpp

### For the pg_statistics table, the following files were created/revised:
src/catalog/database_catalog.cpp
src/catalog/catalog_accessor.cpp
src/catalog/postgres/builder.cpp
src/include/catalog/catalog_accessor.h
src/include/catalog/database_catalog.h
src/include/catalog/postgres/builder.h
src/include/catalog/postgres/pg_statistic.h
src/include/storage/recovery/recovery_manager.h
src/storage/recovery/recovery_manager.cpp
test/catalog/catalog_test.cpp
test/optimizer/stats_catalog_test.cpp

### For the Analyze translator, the following files were created/revised:
src/binder/bind_node_visitor.cpp
src/execution/compiler/operator/analyze_translator.cpp
src/include/execution/compiler/operator/analyze_translator.h
src/include/optimizer/child_property_deriver.h
src/include/optimizer/input_column_deriver.h
src/include/optimizer/statistics/column_stats.h
src/optimizer/child_property_deriver.cpp
src/optimizer/input_column_deriver.cpp
src/optimizer/plan_generator.cpp
src/optimizer/query_to_operator_transformer.cpp
src/optimizer/rules/implementation_rules.cpp
test/binder/binder_test.cpp
test/optimizer/operator_transformer_test.cpp
test/optimizer/stats_catalog_test.cpp

### For the TopKAggregate, the following files were created/revised:
src/execution/compiler/codegen.cpp
src/execution/sema/sema_builtin.cpp
src/execution/vm/bytecode_generator.cpp
src/execution/vm/vm.cpp
src/include/execution/ast/type.h
src/include/execution/sql/aggregators.h
src/include/execution/vm/bytecode_generator.h
src/include/execution/vm/bytecode_handlers.h
src/include/execution/vm/bytecodes.h
src/include/optimizer/statistics/count_min_sketch.h
src/include/optimizer/statistics/top_k_elements.h
src/include/parser/expression/aggregate_expression.h
test/execution/aggregators_test.cpp
third_party/madoka/sketch.cc
third_party/madoka/sketch.h

## Architectural Design
The statistics code consists of several parts. One part was creating a new catalog, analogous to “pg_statistics” in Postgres, to store statistics information and replace the existing StatsStorage class. This catalog contains a tuple describing statistics for each column in the database, which is created each time a new column is added. It supports storing different types of statistics as byte arrays, in serialized format. Initially, we are focused on supporting the TopKAggregator object, which once computed for a column, will be serialised into a byte array and stored in the pg_statistics table.

Another part was writing a new translator to generate bytecode for the Analyze statement, which will be located with the other translators. To implement this, the LogicalAnalyze node was created with two child nodes: a LogicalGet child node to retrieve tuples from the source table to be analyzed, and a LogicalGet child node to retrieve the corresponding tuples from the pg_statistic table. The Analyze translator would then involve creating a "lower" translator to aggregate the tuples from the left child node, and an "upper" translator in a different pipeline to update the pg_statistics table with tuples from the right child node.

There are two cost models - one to quickly calculate a lower bound cost of the plan node, and the other to do a more detailed cost analysis. 

The optimizer first gets the lower bound cost calculation via the initial cost model - if it is higher than the upper bound cost of the group, it is pruned from the possible. Otherwise, it will call the real cost model, which will do a complete cost analysis including all CPU costs.

## Design Rationale

In order for the statistics to be usable by the rest of the system, it was decided to use a statistics table, so that the data would be persistent as well as easily queryable. However, for the statistics data structures themselves, we will serialize them to a byte array in the statistics tables in order to abstract away the details of specialized data structures such as the external library used for CountMinSketch.

Having two cost models to do the initial and final costing allows minimal change to the existing infrastructure for the cost model code, and keeps the number of files changed to a minimum. 

## Testing Plan

### Cost model tests:
The cost model uses statistics that are synthetically populated with data, and compares the costs of different plan nodes using those statistics. It then checks that the correct plan node was selected (that plan node has the lowest cost).

The tests have also been expanded to have the ability to randomly generate a dataset of numbers with a certain distribution, then calculate statistics on that dataset and use those in the cost model (rather than hard-coding stats not based on real data).

### Statistics tests:
Correctness: the translator will be checked by ensuring the bytecode it generates is able to successfully compute the statistics with the expected values. The serialization/deserialization functions can be tested to ensure that statistics values are preserved by a serialization, and the code to generate pg_statistics can be tested to ensure that the statistics data that is stored matches the data that should be present.

Performance: once the ANALYZE query is able to store data in pg_statistics, it will be benchmarked to ensure that the translator and accessing pg_statistics is not a bottleneck.


## Trade-offs and Potential Problems:

For the statistics infrastructure, the main trade-off was to determine how to store statistics data in a relatively structured way, so that it can be used most easily when computing cost models. We decided to use a table because it would help us persist the relevant data, but for the more complex data structures, decided to try serializing them as a byte array, rather than embedding their contents in a structured format, for greater flexibility. This is similar to the approach taken by Postgres, and avoids the extra complexity that would be introduced by e.g. trying to encode information about the top K elements into a table format.

A potential problem is figuring out the right format for this serialized data: for instance, it would be beneficial to include some kind of versioning, to prevent when trying to access data from different versions of the DBMS.

Another trade-off was the design to introduce child nodes to the LogicalAnalyze node. This made the translator code easier to write, reduced code duplication, and made it possible for the optimizer to decide the best way to scan those tables (e.g. selecting tuples from the pg_statistic table should ideally use an index scan). However, this design makes it more difficult for the ANALYZE statement to scan all tables in a database, which is what the Postgres equivalent does when no argument is passed. Supporting this would require a refactor of the existing code, so that the Analyze translator is able to output code iterating over multiple different table IDs.

## Future Work:

The cost model can be elaborated upon in the future — many detailed cost estimates of plan nodes will not exist, so calculations of those can be implemented to make the cost model more complete in its cost analysis. 

The statistics infrastructure can be expanded to support storing more types of statistics in the future than those mentioned above — for instance, supporting a histogram type would be a logical next step. It would also benefit from a more extensible implementation of the Analyze command that is able to aggregate tuples from all tables in a database.
