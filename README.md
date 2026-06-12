import javax.swing.JOptionPane;

public class Main {
    public static void main(String[] args) {
        // Первый вопрос
        int answer1 = JOptionPane.showConfirmDialog(null,
                "Вы любите программировать?",
                "Вопрос 1",
                JOptionPane.YES_NO_OPTION);

        // Второй вопрос
        int answer2 = JOptionPane.showConfirmDialog(null,
                "Вы любите кофе?",
                "Вопрос 2",
                JOptionPane.YES_NO_OPTION);

        // Анализ ответов
        String result;
        if (answer1 == JOptionPane.YES_OPTION && answer2 == JOptionPane.YES_OPTION) {
            result = "Вы - настоящий программист!";
        } else if (answer1 == JOptionPane.YES_OPTION && answer2 == JOptionPane.NO_OPTION) {
            result = "Возможно, вы frontend-разработчик?";
        } else if (answer1 == JOptionPane.NO_OPTION && answer2 == JOptionPane.YES_OPTION) {
            result = "Вы любите отдыхать?";
        } else {
            result = "Вы не программист.";
        }

        // Вывод результата
        JOptionPane.showMessageDialog(null, result, "Результат", JOptionPane.INFORMATION_MESSAGE);
    }
}
