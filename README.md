import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

class ItemMenu {
    String nome;
    double preco;

    ItemMenu(String nome, double preco) {
        this.nome = nome;
        this.preco = preco;
    }
}

public class RestaurantGUISystem extends JFrame {
    private static Map<String, ItemMenu> menu = new HashMap<>();
    private static List<ItemMenu> pedido = new ArrayList<>();
    private JTextArea menuArea;
    private JTextArea pedidoArea;
    private JLabel totalLabel;

    public RestaurantGUISystem() {
        inicializarMenu();
        setupGUI();
    }

    private void inicializarMenu() {
        menu.put("Pizza", new ItemMenu("Pizza", 25.00));
        menu.put("Hambúrguer", new ItemMenu("Hambúrguer", 15.00));
        menu.put("Salada", new ItemMenu("Salada", 10.00));
        menu.put("Refrigerante", new ItemMenu("Refrigerante", 5.00));
    }

    private void setupGUI() {
        setTitle("Sistema de Restaurante");
        setSize(500, 400);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout());

        // Painel do Menu
        JPanel menuPanel = new JPanel(new BorderLayout());
        menuPanel.setBorder(BorderFactory.createTitledBorder("Menu"));
        menuArea = new JTextArea();
        menuArea.setEditable(false);
        atualizarMenu();
        menuPanel.add(new JScrollPane(menuArea), BorderLayout.CENTER);

        // Painel de Ações
        JPanel actionPanel = new JPanel(new GridLayout(4, 1));
        JButton addButton = new JButton("Adicionar ao Pedido");
        JButton viewButton = new JButton("Ver Pedido");
        JButton totalButton = new JButton("Calcular Total");
        JButton clearButton = new JButton("Limpar Pedido");

        addButton.addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                String item = JOptionPane.showInputDialog("Digite o nome do item:");
                if (item != null && menu.containsKey(item)) {
                    pedido.add(menu.get(item));
                    JOptionPane.showMessageDialog(null, item + " adicionado ao pedido!");
                } else {
                    JOptionPane.showMessageDialog(null, "Item não encontrado no menu.");
                }
            }
        });

        viewButton.addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                atualizarPedido();
            }
        });

        totalButton.addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                double total = 0;
                for (ItemMenu item : pedido) {
                    total += item.preco;
                }
                JOptionPane.showMessageDialog(null, "Total do pedido: R$ " + total);
                pedido.clear();
                atualizarPedido();
                totalLabel.setText("Total: R$ 0.00");
            }
        });

        clearButton.addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                pedido.clear();
                atualizarPedido();
                totalLabel.setText("Total: R$ 0.00");
            }
        });

        actionPanel.add(addButton);
        actionPanel.add(viewButton);
        actionPanel.add(totalButton);
        actionPanel.add(clearButton);

        // Painel do Pedido
        JPanel pedidoPanel = new JPanel(new BorderLayout());
        pedidoPanel.setBorder(BorderFactory.createTitledBorder("Pedido Atual"));
        pedidoArea = new JTextArea();
        pedidoArea.setEditable(false);
        totalLabel = new JLabel("Total: R$ 0.00");
        pedidoPanel.add(new JScrollPane(pedidoArea), BorderLayout.CENTER);
        pedidoPanel.add(totalLabel, BorderLayout.SOUTH);

        // Adicionar painéis à janela
        add(menuPanel, BorderLayout.WEST);
        add(actionPanel, BorderLayout.CENTER);
        add(pedidoPanel, BorderLayout.EAST);
    }

    private void atualizarMenu() {
        menuArea.setText("");
        for (Map.Entry<String, ItemMenu> entry : menu.entrySet()) {
            menuArea.append(entry.getKey() + " - R$ " + entry.getValue().preco + "\n");
        }
    }

    private void atualizarPedido() {
        pedidoArea.setText("");
        double total = 0;
        for (ItemMenu item : pedido) {
            pedidoArea.append(item.nome + " - R$ " + item.preco + "\n");
            total += item.preco;
        }
        totalLabel.setText("Total: R$ " + total);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(new Runnable() {
            @Override
            public void run() {
                new RestaurantGUISystem().setVisible(true);
            }
        });
    }
}
