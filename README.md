import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
public class StudentManagementSystem extends JFrame {
 // Student inner class
 class Student {
 int id;
 String name, course;
 Student(int id, String name, String course) {
 this.id = id;
 this.name = name;
 this.course = course;
 }
 public String toString() {
 return id + " - " + name + " - " + course;
 }
 }
 // Components
 private JTextField idField, nameField, courseField;
 private JTextArea displayArea;
 private ArrayList<Student> students = new ArrayList<>();
 // Constructor (GUI setup)
 public StudentManagementSystem() {
 setTitle("Student Management System");
 setSize(500, 400);
 setDefaultCloseOperation(EXIT_ON_CLOSE);
 setLayout(new FlowLayout());
 // Labels & Fields
 add(new JLabel("ID:"));
 idField = new JTextField(10);
 add(idField);
 add(new JLabel("Name:"));
 nameField = new JTextField(10);
 add(nameField);
 add(new JLabel("Course:"));
 courseField = new JTextField(10);
 add(courseField);
 // Buttons
 JButton addBtn = new JButton("Add");
 JButton viewBtn = new JButton("View");
  JButton updateBtn = new JButton("Update");
 JButton deleteBtn = new JButton("Delete");
 add(addBtn);
 add(viewBtn);
 add(updateBtn);
 add(deleteBtn);
 // Display area
 displayArea = new JTextArea(10, 40);
 displayArea.setEditable(false);
 add(new JScrollPane(displayArea));
 // Button Actions
 addBtn.addActionListener(e -> addStudent());
 viewBtn.addActionListener(e -> viewStudents());
 updateBtn.addActionListener(e -> updateStudent());
 deleteBtn.addActionListener(e -> deleteStudent());
 }
 // Methods
 private void addStudent() {
 try {
 int id = Integer.parseInt(idField.getText());
 String name = nameField.getText();
 String course = courseField.getText();
 students.add(new Student(id, name, course));
 clearFields();
 JOptionPane.showMessageDialog(this, "Student Added!");
 } catch (Exception e) {
 JOptionPane.showMessageDialog(this, "Invalid Input!");
 }
 }
 private void viewStudents() {
 displayArea.setText("");
 for (Student s : students) {
 displayArea.append(s.toString() + "\n");
 }
 }
 private void updateStudent() {
 try {
 int id = Integer.parseInt(idField.getText());
 for (Student s : students) {
 if (s.id == id) {
 s.name = nameField.getText();
 s.course = courseField.getText();
 JOptionPane.showMessageDialog(this, "Updated!");
 return;
 }}
 JOptionPane.showMessageDialog(this, "Student not found!");
 } catch (Exception e) {
 JOptionPane.showMessageDialog(this, "Invalid Input!");
 }
 }
 private void deleteStudent() {
 try {
 int id = Integer.parseInt(idField.getText());
 students.removeIf(s -> s.id == id);
 JOptionPane.showMessageDialog(this, "Deleted!");
 } catch (Exception e) {
 JOptionPane.showMessageDialog(this, "Invalid Input!");
 }
 }
 private void clearFields() {
 idField.setText("");
 nameField.setText("");
 courseField.setText("");
 }
 // Main method
 public static void main(String[] args) {
 new StudentManagementSystem().setVisible(true);
 }
}
