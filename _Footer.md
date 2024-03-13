import java.util.Scanner;

public class assiment {

    //waxan sameyanyaa code taasi oo soo ishegayo bilaha sanadka sida 1-12 labo iyo tobanka bish ee sanadka
        public static void main(String[] args) {
            Scanner input = new Scanner(System.in);

            System.out.print("Geli lambar bilada (1-12): ");
            int month = input.nextInt();
//waxan abuurey variable tasi oo ihunayo malamalah bilaha
            int days;

            switch (month) {
                case 1: // Jannaayo
                case 3: // Maarso
                case 5: // Maajo
                case 7: // Luulyo
                case 8: // Agoosto
                case 10: // Oktoobar
                case 12: // Disembar
                    days = 31;
                    break;
                case 4: // Abriil
                case 6: // Juun
                case 9: // Sebtembar
                case 11: // Nofembar
                    days = 30;
                    break;
                case 2: // Febraayo
                    System.out.print("Geli sannadka: ");
                    int year = input.nextInt();
                    if (isLeapYear(year)) {
                        days = 29;
                    } else {
                        days = 28;
                    }
                    break;
                default:
                    System.out.println("waxad soogelisey ma.ahn billa jirto.");
                    return;
            }

            System.out.println("Tirada maalamah sanadka lagu jiro: " + days);
        }

        public static boolean isLeapYear(int year) {
            return (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0);
        }

}



