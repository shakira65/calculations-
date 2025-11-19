# calculations-

Author- Shakira Murshida


class Calculate {

    void sum(int x, int y) {
        int r = x + y;
        multiplication(r);
    }

    void multiplication(int a) {
        int m = a * a;
        System.out.println(m);
    }
}


class Main {

    public static void main(String[] args) {
        Calculate c = new Calculate();

        c.sum(10, 20);   
    }
}
