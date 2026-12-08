//import libraries
import javax.swing.*;
import java.awt.*;
import java.util.Scanner;
// creating a node class
class Node
 {
    int data;
    Node left, right;

    Node(int data) {
        this.data = data;
        left = right = null;
    }
}
//contains operations done on BST
class BST {
    Node root;

    Node insert(Node root, int data) {
        if (root == null) {
            return new Node(data);
        }

        if (data < root.data) {
            root.left = insert(root.left, data);
        } else if (data > root.data) {
            root.right = insert(root.right, data);
        }

        return root;
    }

    void inorder(Node root) {
        if (root != null) {
            inorder(root.left);
            System.out.print(root.data + " ");
            inorder(root.right);
        }
    }

    void preorder(Node root) {
        if (root != null) {
            System.out.print(root.data + " ");
            preorder(root.left);
            preorder(root.right);
        }
    }

    void postorder(Node root) {
        if (root != null) {
            postorder(root.left);
            postorder(root.right);
            System.out.print(root.data + " ");
        }
    }
    void levelOrder(Node root) {

    if (root == null)
        return;

    Queue<Node> queue = new LinkedList<>();
    queue.add(root);

    while (!queue.isEmpty()) {

        Node current = queue.poll();

        System.out.print(current.data + " ");

        if (current.left != null)
            queue.add(current.left);

        if (current.right != null)
            queue.add(current.right);
    }
}
}

class TreePanel extends JPanel {

    Node root;

    TreePanel(Node root) {
        this.root = root;
        setBackground(Color.WHITE);
    }

    @Override
    protected void paintComponent(Graphics g)
     {
        g.setFont(new Font("Arial", Font.BOLD, 24));
        g.drawString("Binary Search Tree Visualizer", 300, 30);
        super.paintComponent(g);

        if (root != null) {
            drawTree(g, root, getWidth() / 2, 80, 180);
        }
    }

    private void drawTree(Graphics g, Node node, int x, int y, int gap) {

        g.setColor(Color.CYAN);
        g.fillOval(x - 20, y - 20, 40, 40);

        g.setColor(Color.BLACK);
        g.drawOval(x - 20, y - 20, 40, 40);

        g.drawString(String.valueOf(node.data), x - 8, y + 5);

        if (node.left != null) {
            g.drawLine(x, y + 20, x - gap, y + 80 - 20);
            drawTree(g, node.left, x - gap, y + 80, gap / 2);
        }

        if (node.right != null) {
            g.drawLine(x, y + 20, x + gap, y + 80 - 20);
            drawTree(g, node.right, x + gap, y + 80, gap / 2);
        }
    }
}

public class BinarySearchTree {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);
        BST tree = new BST();

        System.out.print("How many numbers do you want to insert? ");
        int n = input.nextInt();

        System.out.println("Enter the numbers:");

        for (int i = 0; i < n; i++) {
            int num = input.nextInt();
            tree.root = tree.insert(tree.root, num);
        }

        System.out.println("\nInorder Traversal:");
        tree.inorder(tree.root);

        System.out.println("\n\nPreorder Traversal:");
        tree.preorder(tree.root);

        System.out.println("\n\nPostorder Traversal:");
        tree.postorder(tree.root);

        JFrame frame = new JFrame("Binary Search Tree");
        frame.setSize(1000, 700);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setLocationRelativeTo(null);

        TreePanel panel = new TreePanel(tree.root);
        frame.add(panel);

        frame.setVisible(true);

        input.close();
    }
}
