# Generic-Contact-
A simple, reusable contact management system for storing and organizing contact details
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;
import java.io.*;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.Base64;
import java.util.Collections;
import java.util.List;
import java.util.UUID;

public class ContactManagerApp extends JFrame {

    // ENUM
    public enum Category {
        PERSONAL, FAMILY, FRIEND,
        COLLEAGUE, INSTITUTIONAL, OTHER
    }

    // INTERFACE
    public interface Identifiable extends Serializable {
        String getId();
    }

    // CUSTOM EXCEPTIONS
    public static class DuplicateContactException extends Exception {
        public DuplicateContactException(String message) {
            super(message);
        }
    }

    public static class InvalidContactException extends Exception {
        public InvalidContactException(String message) {
            super(message);
        }
    }

    // GENERIC REPOSITORY
    public static class Repository<T extends Identifiable> {

        private final List<T> items = new ArrayList<T>();

        public void add(T item) {
            items.add(item);
        }

        public boolean removeById(String id) {
            return items.removeIf(
                item -> item.getId().equals(id)
            );
        }

        public T findById(String id) {
            for (T item : items) {
                if (item.getId().equals(id)) {
                    return item;
                }
            }
            return null;
        }

        public List<T> getAll() {
            return new ArrayList<T>(items);
        }

        public int size() {
            return items.size();
        }
    }

    // ABSTRACT PERSON CLASS
    public static abstract class Person implements Serializable {

        private String name;

        public Person(String name) {
            this.name = name;
        }

        public String getName() {
            return name;
        }

        public void setName(String name) {
            this.name = name;
        }

        public abstract String displayLabel();
    }

    // ADDRESS CLASS
    public static class Address implements Identifiable {

        private final String id;
        private final String street;
        private final String city;
        private final String state;
        private final String pin;

        public Address(
            String street,
            String city,
            String state,
            String pin
        ) {
            this.id = UUID.randomUUID().toString();
            this.street = clean(street);
            this.city = clean(city);
            this.state = clean(state);
            this.pin = clean(pin);
        }

        private static String clean(String value) {
            return value == null ? "" : value.trim();
        }

        public String getId() {
            return id;
        }

        public String getStreet() {
            return street;
        }

        public String getCity() {
            return city;
        }

        public String getState() {
            return state;
        }

        public String getPin() {
            return pin;
        }

        @Override
        public String toString() {
            List<String> parts = new ArrayList<String>();

            if (!street.isEmpty()) parts.add(street);
            if (!city.isEmpty()) parts.add(city);
            if (!state.isEmpty()) parts.add(state);
            if (!pin.isEmpty()) parts.add(pin);

            if (parts.isEmpty()) return "-";

            return String.join(", ", parts);
        }
    }

    // CONTACT CLASS
    public static class Contact extends Person implements Identifiable {

        private final String id;
        private String phone;
        private String email;
        private Category category;
        private Address address;

        public Contact(
            String name,
            String phone,
            String email,
            Category category,
            Address address
        ) {
            super(name);

            this.id = UUID.randomUUID().toString();
            this.phone = phone;
            this.email = email;
            this.category = category;
            this.address = address;
        }

        public String getId() {
            return id;
        }

        public String getPhone() {
            return phone;
        }

        public String getEmail() {
            return email;
        }

        public Category getCategory() {
            return category;
        }

        public Address getAddress() {
            return address;
        }

        public void update(
            String name,
            String phone,
            String email,
            Category category,
            Address address
        ) {
            setName(name);
            this.phone = phone;
            this.email = email;
            this.category = category;
            this.address = address;
        }

        @Override
        public String displayLabel() {
            return getName() + " (" + category + ")";
        }
    }

    // FILE STORAGE
    private static final String DATA_FILE = "contacts.txt";

    private final Repository<Contact> contacts =
        new Repository<Contact>();

    private final Repository<Address> addresses =
        new Repository<Address>();

    // TABLE
    private final DefaultTableModel tableModel =
        new DefaultTableModel(
            new Object[]{
                "ID", "Name", "Phone",
                "Email", "Category", "Address"
            }, 0
        ) {
            @Override
            public boolean isCellEditable(int row, int column) {
                return false;
            }
        };

    private final JTable contactTable = new JTable(tableModel);

    private final JTextField searchField = new JTextField(16);

    private final JComboBox<String> searchType =
        new JComboBox<String>(
            new String[]{
                "All fields", "Name", "Phone", "Category"
            }
        );

    private final JComboBox<String> categoryFilter =
        new JComboBox<String>();

    private final JLabel statusLabel = new JLabel("Ready");

    // FORM FIELDS
    private final JTextField nameField = new JTextField(22);
    private final JTextField phoneField = new JTextField(22);
    private final JTextField emailField = new JTextField(22);
    private final JTextField streetField = new JTextField(22);
    private final JTextField cityField = new JTextField(22);
    private final JTextField stateField = new JTextField(22);
    private final JTextField pinField = new JTextField(22);

    private final JComboBox<Category> categoryBox =
        new JComboBox<Category>(Category.values());

    // CARD LAYOUT
    private final CardLayout cardLayout = new CardLayout();
    private final JPanel cards = new JPanel(cardLayout);

    private Contact editingContact = null;

    // CONSTRUCTOR
    public ContactManagerApp() {

        super("ConnectHub - Contact and Address Book");

        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(1100, 680);
        setMinimumSize(new Dimension(850, 560));
        setLocationRelativeTo(null);

        cards.add(createHomePage(), "HOME");
        cards.add(createFormPage(), "FORM");

        setContentPane(cards);

        loadData();
        refreshTable(contacts.getAll());

        cardLayout.show(cards, "HOME");
    }

    // HOME PAGE
    private JPanel createHomePage() {

        JPanel root = new JPanel(new BorderLayout(12, 12));

        root.setBorder(
            BorderFactory.createEmptyBorder(16, 16, 12, 16)
        );

        root.setBackground(new Color(239, 246, 250));

        // HEADER
        JPanel header = new JPanel(new BorderLayout());

        header.setBackground(new Color(31, 45, 85));

        header.setBorder(
            BorderFactory.createEmptyBorder(16, 20, 16, 20)
        );

        JLabel title = new JLabel("ConnectHub");

        title.setForeground(Color.WHITE);
        title.setFont(
            new Font("SansSerif", Font.BOLD, 28)
        );

        JLabel subtitle =
            new JLabel("Your contacts, neatly connected");

        subtitle.setForeground(new Color(220, 230, 245));

        subtitle.setFont(
            new Font("SansSerif", Font.PLAIN, 14)
        );

        header.add(title, BorderLayout.NORTH);
        header.add(subtitle, BorderLayout.SOUTH);

        root.add(header, BorderLayout.NORTH);

        // TOOLBAR
        JPanel center = new JPanel(new BorderLayout(8, 10));
        center.setOpaque(false);

        JPanel toolbar =
            new JPanel(new FlowLayout(FlowLayout.LEFT, 7, 5));

        toolbar.setOpaque(false);

        JButton addButton =
            makeButton("Add Contact", new Color(0, 150, 136));

        JButton editButton =
            makeButton("Edit", new Color(31, 45, 85));

        JButton deleteButton =
            makeButton("Delete", new Color(190, 65, 75));

        JButton searchButton =
            makeButton("Search", new Color(0, 150, 136));

        JButton showAllButton =
            makeButton("Show All", new Color(90, 110, 130));

        JButton saveButton =
            makeButton("Save", new Color(100, 80, 160));

        toolbar.add(addButton);
        toolbar.add(editButton);
        toolbar.add(deleteButton);
        toolbar.add(new JLabel("Search:"));
        toolbar.add(searchField);
        toolbar.add(searchType);
        toolbar.add(searchButton);
        toolbar.add(showAllButton);
        toolbar.add(new JLabel("Category:"));

        categoryFilter.addItem("All categories");

        for (Category category : Category.values()) {
            categoryFilter.addItem(category.name());
        }

        toolbar.add(categoryFilter);
        toolbar.add(saveButton);

        center.add(toolbar, BorderLayout.NORTH);

        // CONTACT TABLE
        contactTable.setRowHeight(28);

        contactTable.setFont(
            new Font("SansSerif", Font.PLAIN, 13)
        );

        contactTable.getTableHeader().setFont(
            new Font("SansSerif", Font.BOLD, 13)
        );

        contactTable.getTableHeader().setBackground(
            new Color(218, 232, 242)
        );

        contactTable.setSelectionBackground(
            new Color(190, 225, 220)
        );

        contactTable.setAutoCreateRowSorter(true);

        JScrollPane scrollPane =
            new JScrollPane(contactTable);

        center.add(scrollPane, BorderLayout.CENTER);

        root.add(center, BorderLayout.CENTER);

        // STATUS BAR
        statusLabel.setOpaque(true);

        statusLabel.setBackground(
            new Color(224, 237, 241)
        );

        statusLabel.setBorder(
            BorderFactory.createEmptyBorder(8, 8, 8, 8)
        );

        root.add(statusLabel, BorderLayout.SOUTH);

        // BUTTON ACTIONS
        addButton.addActionListener(e -> openForm(null));

        editButton.addActionListener(e -> {
            Contact selected = getSelectedContact();

            if (selected != null) {
                openForm(selected);
            }
        });

        deleteButton.addActionListener(e -> deleteSelected());

        searchButton.addActionListener(e -> performSearch());

        searchField.addActionListener(e -> performSearch());

        showAllButton.addActionListener(e -> {
            searchField.setText("");
            searchType.setSelectedIndex(0);
            categoryFilter.setSelectedIndex(0);
            refreshTable(contacts.getAll());
        });

        saveButton.addActionListener(e -> {
            if (saveData()) {
                statusLabel.setText("Contacts saved successfully!");
            }
        });

        categoryFilter.addActionListener(
            e -> applyCategoryFilter()
        );

        return root;
    }

    // CONTACT FORM PAGE
    private JPanel createFormPage() {

        JPanel root = new JPanel(new BorderLayout(10, 10));

        root.setBorder(
            BorderFactory.createEmptyBorder(22, 22, 22, 22)
        );

        root.setBackground(new Color(239, 246, 250));

        JLabel heading = new JLabel("Contact Details");

        heading.setFont(
            new Font("SansSerif", Font.BOLD, 25)
        );

        heading.setForeground(new Color(31, 45, 85));

        root.add(heading, BorderLayout.NORTH);

        JPanel form = new JPanel(new GridBagLayout());

        form.setBackground(Color.WHITE);

        form.setBorder(
            BorderFactory.createCompoundBorder(
                BorderFactory.createLineBorder(
                    new Color(210, 220, 230)
                ),
                BorderFactory.createEmptyBorder(
                    20, 20, 20, 20
                )
            )
        );

        GridBagConstraints gbc = new GridBagConstraints();

        gbc.insets = new Insets(7, 7, 7, 7);
        gbc.fill = GridBagConstraints.HORIZONTAL;
        gbc.anchor = GridBagConstraints.WEST;

        addFormRow(form, gbc, 0, "Full Name *", nameField);
        addFormRow(form, gbc, 1, "Phone Number *", phoneField);
        addFormRow(form, gbc, 2, "Email", emailField);
        addFormRow(form, gbc, 3, "Category", categoryBox);
        addFormRow(form, gbc, 4, "Street / Address", streetField);
        addFormRow(form, gbc, 5, "City", cityField);
        addFormRow(form, gbc, 6, "State", stateField);
        addFormRow(form, gbc, 7, "PIN Code", pinField);

        root.add(form, BorderLayout.CENTER);

        JPanel buttons =
            new JPanel(new FlowLayout(FlowLayout.RIGHT));

        buttons.setOpaque(false);

        JButton saveButton =
            makeButton("Save Contact", new Color(0, 150, 136));

        JButton cancelButton =
            makeButton("Cancel", new Color(90, 110, 130));

        buttons.add(saveButton);
        buttons.add(cancelButton);

        root.add(buttons, BorderLayout.SOUTH);

        saveButton.addActionListener(
            e -> saveContactFromForm()
        );

        cancelButton.addActionListener(e -> {
            editingContact = null;
            cardLayout.show(cards, "HOME");
        });

        return root;
    }

    // FORM ROW
    private void addFormRow(
        JPanel panel,
        GridBagConstraints gbc,
        int row,
        String label,
        Component field
    ) {

        gbc.gridy = row;
        gbc.gridx = 0;
        gbc.weightx = 0.25;

        panel.add(new JLabel(label), gbc);

        gbc.gridx = 1;
        gbc.weightx = 0.75;

        panel.add(field, gbc);
    }

    // BUTTON DESIGN
    private JButton makeButton(String text, Color color) {

        JButton button = new JButton(text);

        button.setBackground(color);
        button.setForeground(Color.WHITE);
        button.setFocusPainted(false);

        button.setFont(
            new Font("SansSerif", Font.BOLD, 12)
        );

        button.setMargin(new Insets(8, 12, 8, 12));

        return button;
    }

    // OPEN ADD OR EDIT FORM
    private void openForm(Contact contact) {

        editingContact = contact;

        if (contact == null) {

            nameField.setText("");
            phoneField.setText("");
            emailField.setText("");

            categoryBox.setSelectedItem(Category.PERSONAL);

            streetField.setText("");
            cityField.setText("");
            stateField.setText("");
            pinField.setText("");

        } else {

            nameField.setText(contact.getName());
            phoneField.setText(contact.getPhone());
            emailField.setText(contact.getEmail());

            categoryBox.setSelectedItem(
                contact.getCategory()
            );

            Address address = contact.getAddress();

            if (address == null) {

                streetField.setText("");
                cityField.setText("");
                stateField.setText("");
                pinField.setText("");

            } else {

                streetField.setText(address.getStreet());
                cityField.setText(address.getCity());
                stateField.setText(address.getState());
                pinField.setText(address.getPin());
            }
        }

        cardLayout.show(cards, "FORM");
        nameField.requestFocusInWindow();
    }

    // SAVE CONTACT FROM FORM
    private void saveContactFromForm() {

        try {

            String name = nameField.getText().trim();
            String phone = phoneField.getText().trim();
            String email = emailField.getText().trim();
            String pin = pinField.getText().trim();

            validateContact(name, phone, email, pin);

            // CHECK DUPLICATE PHONE
            for (Contact contact : contacts.getAll()) {

                if (contact.getPhone().equals(phone)) {

                    if (editingContact == null ||
                        !contact.getId().equals(
                            editingContact.getId()
                        )) {

                        throw new DuplicateContactException(
                            "A contact with this phone number already exists."
                        );
                    }
                }
            }

            Address address = new Address(
                streetField.getText(),
                cityField.getText(),
                stateField.getText(),
                pin
            );

            Category selectedCategory =
                (Category) categoryBox.getSelectedItem();

            if (editingContact == null) {

                Contact newContact = new Contact(
                    name,
                    phone,
                    email,
                    selectedCategory,
                    address
                );

                contacts.add(newContact);
                addresses.add(address);

                statusLabel.setText(
                    "Contact added: " +
                    newContact.displayLabel()
                );

            } else {

                editingContact.update(
                    name,
                    phone,
                    email,
                    selectedCategory,
                    address
                );

                addresses.add(address);

                statusLabel.setText(
                    "Contact updated: " +
                    editingContact.displayLabel()
                );
            }

            boolean saved = saveData();

            refreshTable(contacts.getAll());

            editingContact = null;

            cardLayout.show(cards, "HOME");

            if (saved) {
                statusLabel.setText(
                    "Contact saved successfully!"
                );
            }

        } catch (InvalidContactException ex) {

            showMessage(ex.getMessage(), "Invalid Contact");

        } catch (DuplicateContactException ex) {

            showMessage(ex.getMessage(), "Duplicate Contact");
        }
    }

    // INPUT VALIDATION
    private void validateContact(
        String name,
        String phone,
        String email,
        String pin
    ) throws InvalidContactException {

        if (name.isEmpty()) {
            throw new InvalidContactException(
                "Name is required."
            );
        }

        if (!phone.matches("[0-9+() -]{7,20}") ||
            phone.replaceAll("[^0-9]", "").length() < 7) {

            throw new InvalidContactException(
                "Enter a valid phone number containing at least 7 digits."
            );
        }

        if (!email.isEmpty() &&
            !email.matches(
                "^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$"
            )) {

            throw new InvalidContactException(
                "Enter a valid email address."
            );
        }

        if (!pin.isEmpty() &&
            !pin.matches("[0-9]{5,6}")) {

            throw new InvalidContactException(
                "PIN code must contain 5 or 6 digits."
            );
        }
    }

    // SEARCH BY NAME
    private List<Contact> search(String name) {

        List<Contact> result = new ArrayList<Contact>();

        for (Contact contact : contacts.getAll()) {

            if (contact.getName().toLowerCase()
                .contains(name.toLowerCase())) {

                result.add(contact);
            }
        }

        return result;
    }

    // SEARCH BY PHONE - METHOD OVERLOADING
    private List<Contact> search(String phone, int phoneSearch) {

        List<Contact> result = new ArrayList<Contact>();

        for (Contact contact : contacts.getAll()) {

            if (contact.getPhone().contains(phone)) {
                result.add(contact);
            }
        }

        return result;
    }

    // SEARCH BY CATEGORY - METHOD OVERLOADING
    private List<Contact> search(Category category) {

        List<Contact> result = new ArrayList<Contact>();

        for (Contact contact : contacts.getAll()) {

            if (contact.getCategory() == category) {
                result.add(contact);
            }
        }

        return result;
    }

    // SEARCH FUNCTION
    private void performSearch() {

        String query = searchField.getText().trim();

        String type = (String) searchType.getSelectedItem();

        List<Contact> result = new ArrayList<Contact>();

        if (query.isEmpty()) {

            result = contacts.getAll();

        } else if ("Name".equals(type)) {

            result = search(query);

        } else if ("Phone".equals(type)) {

            result = search(query, 1);

        } else if ("Category".equals(type)) {

            try {

                result = search(
                    Category.valueOf(query.toUpperCase())
                );

            } catch (IllegalArgumentException ex) {

                result = Collections.emptyList();
            }

        } else {

            for (Contact contact : contacts.getAll()) {

                String q = query.toLowerCase();

                if (contact.getName().toLowerCase().contains(q) ||
                    contact.getPhone().contains(query) ||
                    contact.getEmail().toLowerCase().contains(q) ||
                    contact.getCategory().name()
                        .toLowerCase().contains(q) ||
                    contact.getAddress().toString()
                        .toLowerCase().contains(q)) {

                    result.add(contact);
                }
            }
        }

        refreshTable(result);

        statusLabel.setText(
            "Search results: " + result.size()
        );
    }

    // CATEGORY FILTER
    private void applyCategoryFilter() {

        String selected =
            (String) categoryFilter.getSelectedItem();

        if (selected == null ||
            "All categories".equals(selected)) {

            refreshTable(contacts.getAll());

        } else {

            refreshTable(
                search(Category.valueOf(selected))
            );
        }
    }

    // GET SELECTED CONTACT
    private Contact getSelectedContact() {

        int selectedRow = contactTable.getSelectedRow();

        if (selectedRow < 0) {

            showMessage(
                "Please select a contact first.",
                "No Selection"
            );

            return null;
        }

        int modelRow =
            contactTable.convertRowIndexToModel(selectedRow);

        String id = String.valueOf(
            tableModel.getValueAt(modelRow, 0)
        );

        return contacts.findById(id);
    }

    // DELETE CONTACT
    private void deleteSelected() {

        Contact selected = getSelectedContact();

        if (selected == null) {
            return;
        }

        int answer = JOptionPane.showConfirmDialog(
            this,
            "Delete " + selected.getName() + "?",
            "Confirm Delete",
            JOptionPane.YES_NO_OPTION
        );

        if (answer == JOptionPane.YES_OPTION) {

            contacts.removeById(selected.getId());

            saveData();

            refreshTable(contacts.getAll());

            statusLabel.setText("Contact deleted.");
        }
    }

    // REFRESH TABLE
    private void refreshTable(List<Contact> list) {

        tableModel.setRowCount(0);

        for (Contact contact : list) {

            tableModel.addRow(new Object[]{
                contact.getId(),
                contact.getName(),
                contact.getPhone(),
                contact.getEmail(),
                contact.getCategory(),
                contact.getAddress()
            });
        }

        // HIDE ID COLUMN
        contactTable.getColumnModel()
            .getColumn(0).setMinWidth(0);

        contactTable.getColumnModel()
            .getColumn(0).setMaxWidth(0);

        contactTable.getColumnModel()
            .getColumn(0).setPreferredWidth(0);

        statusLabel.setText(
            "Total Contacts: " + contacts.size() +
            " | Displaying: " + list.size()
        );
    }

    // ENCODE TEXT
    private String encode(String value) {

        return Base64.getEncoder().encodeToString(
            value.getBytes(StandardCharsets.UTF_8)
        );
    }

    // DECODE TEXT
    private String decode(String value) {

        return new String(
            Base64.getDecoder().decode(value),
            StandardCharsets.UTF_8
        );
    }

    // SAVE DATA USING TEXT FILE
    private boolean saveData() {

        try (
            BufferedWriter writer = new BufferedWriter(
                new OutputStreamWriter(
                    new FileOutputStream(DATA_FILE),
                    StandardCharsets.UTF_8
                )
            )
        ) {

            for (Contact contact : contacts.getAll()) {

                Address address = contact.getAddress();

                String[] fields = {
                    contact.getName(),
                    contact.getPhone(),
                    contact.getEmail(),
                    contact.getCategory().name(),
                    address == null ? "" : address.getStreet(),
                    address == null ? "" : address.getCity(),
                    address == null ? "" : address.getState(),
                    address == null ? "" : address.getPin()
                };

                StringBuilder line = new StringBuilder();

                for (int i = 0; i < fields.length; i++) {

                    if (i > 0) {
                        line.append("|");
                    }

                    line.append(encode(fields[i]));
                }

                writer.write(line.toString());
                writer.newLine();
            }

            return true;

        } catch (IOException ex) {

            showMessage(
                "Could not save contacts: " + ex.getMessage(),
                "File Error"
            );

            return false;
        }
    }

    // LOAD DATA FROM TEXT FILE
    private void loadData() {

        File file = new File(DATA_FILE);

        if (!file.exists()) {
            return;
        }

        try (
            BufferedReader reader = new BufferedReader(
                new InputStreamReader(
                    new FileInputStream(file),
                    StandardCharsets.UTF_8
                )
            )
        ) {

            String line;

            while ((line = reader.readLine()) != null) {

                try {

                    String[] fields = line.split("\\|", -1);

                    if (fields.length != 8) {
                        continue;
                    }

                    String name = decode(fields[0]);
                    String phone = decode(fields[1]);
                    String email = decode(fields[2]);

                    Category category =
                        Category.valueOf(decode(fields[3]));

                    Address address = new Address(
                        decode(fields[4]),
                        decode(fields[5]),
                        decode(fields[6]),
                        decode(fields[7])
                    );

                    Contact contact = new Contact(
                        name,
                        phone,
                        email,
                        category,
                        address
                    );

                    contacts.add(contact);
                    addresses.add(address);

                } catch (IllegalArgumentException ex) {

                    System.out.println(
                        "Skipping invalid contact record."
                    );
                }
            }

        } catch (IOException ex) {

            showMessage(
                "Could not load contacts: " + ex.getMessage(),
                "File Error"
            );
        }
    }

    // MESSAGE
    private void showMessage(String message, String title) {

        JOptionPane.showMessageDialog(
            this,
            message,
            title,
            JOptionPane.INFORMATION_MESSAGE
        );
    }

    // MAIN METHOD
    public static void main(String[] args) {

        if (GraphicsEnvironment.isHeadless()) {

            System.out.println(
                "This application requires a desktop environment."
            );

            return;
        }

        SwingUtilities.invokeLater(() -> {

            try {

                UIManager.setLookAndFeel(
                    UIManager.getSystemLookAndFeelClassName()
                );

            } catch (Exception ignored) {
                // Use default look and feel
            }

            ContactManagerApp app =
                new ContactManagerApp();

            app.setVisible(true);
        });
    }
}
