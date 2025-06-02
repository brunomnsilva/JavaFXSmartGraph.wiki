# Getting Started

This guide will walk you through creating a simple graph and displaying it using JavaFXSmartGraph.

## 1. Create a Graph Model

First, you need to define your graph. The library provides a `Graph` interface and a default implementation `GraphEdgeList`. Vertices and Edges can store any type of data.

```java
import com.brunomnsilva.smartgraph.graph.Graph;
import com.brunomnsilva.smartgraph.graph.GraphEdgeList;
import com.brunomnsilva.smartgraph.graph.Vertex;

public class SimpleGraphExample {

    public static void main(String[] args) {
        // For this example, vertices are Strings and edges are also Strings
        Graph<String, String> g = new GraphEdgeList<>();

        // Add vertices
        Vertex<String> vA = g.insertVertex("A");
        Vertex<String> vB = g.insertVertex("B");
        Vertex<String> vC = g.insertVertex("C");
        Vertex<String> vD = g.insertVertex("D");

        // Add edges
        g.insertEdge(vA, vB, "Edge A-B");
        g.insertEdge(vB, vC, "Edge B-C");
        g.insertEdge(vC, vD, "Edge C-D");
        g.insertEdge(vA, vD, "Edge A-D"); // A direct connection
        g.insertEdge(vA, vC, "Edge A-C"); // Another connection

        System.out.println("Graph created with " + g.numVertices() + " vertices and " + g.numEdges() + " edges.");
    }
}
```

## 2. Create the Graph Visualization Panel

The `SmartGraphPanel` is the JavaFX Node that visualizes your graph.

```java
import com.brunomnsilva.smartgraph.graph.Graph;
import com.brunomnsilva.smartgraph.graph.GraphEdgeList;
import com.brunomnsilva.smartgraph.graph.Vertex;
import com.brunomnsilva.smartgraph.graphview.SmartCircularSortedPlacementStrategy;
import com.brunomnsilva.smartgraph.graphview.SmartGraphPanel;
import com.brunomnsilva.smartgraph.graphview.SmartPlacementStrategy;
import javafx.application.Application;
import javafx.scene.Scene;
import javafx.stage.Stage;

public class MySmartGraphApp extends Application {

    @Override
    public void start(Stage primaryStage) {
        // Create the graph
        Graph<String, String> g = new GraphEdgeList<>();
        Vertex<String> vA = g.insertVertex("A");
        Vertex<String> vB = g.insertVertex("B");
        Vertex<String> vC = g.insertVertex("C");
        Vertex<String> vD = g.insertVertex("D");
        g.insertEdge(vA, vB, "AB");
        g.insertEdge(vB, vC, "BC");
        g.insertEdge(vC, vD, "CD");
        g.insertEdge(vA, vD, "AD");
        g.insertEdge(vA, vC, "AC");

        // Create the visualization panel
        // The second argument is a properties string, e.g., for CSS or behavior
        // The third argument is the placement strategy
        SmartPlacementStrategy strategy = new SmartCircularSortedPlacementStrategy();
        SmartGraphPanel<String, String> graphView = new SmartGraphPanel<>(g, strategy);

        // Create a JavaFX scene and set the stage
        Scene scene = new Scene(graphView, 800, 600);
        primaryStage.setTitle("JavaFXSmartGraph Simple Example");
        primaryStage.setScene(scene);
        primaryStage.show();

        // After the stage is shown, you can typically initialize the view.
        // This is important because layout calculations often depend on the panel being in a scene.
        graphView.init(); // 
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```

## 3. Run the Application

Compile and run `MySmartGraphApp.java`. You should see a window displaying your graph with vertices A, B, C, and D connected by edges. Vertices can be dragged around.
