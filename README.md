# javadsaimport java.util.*;
class Node 
{
    int data;
    Node next;
}
class SLL 
{
    Node head,temp,newNode,prev;
    void insert(int num)
    {
        Node newNode=new Node();
        newNode.data=num;
        newNode.next=null;
        if (head==null)
        {
            head=temp=newNode;
        }
        else
        {
            temp.next=newNode;
            temp=newNode;
        }
    }
    void display()
    {
        temp=head;
        while(temp!=null)
        {
            System.out.print(temp.data+"  ");
            temp=temp.next;
        }
        //System.out.print(temp.data);
    }
    void insertion_at_starting(int A)
    {
        Node newNode=new Node();
        newNode.data=A;
        newNode.next=head;
        head=newNode;
    }
    void inserting_at_ending(int B)
    {
        Node newNode=new Node();
        newNode.data=B;
        newNode.next=null;
        temp=head;
        while(temp.next!=null)
        {
            temp=temp.next;
        }
        temp.next=newNode;
        temp=newNode;
    }
    void insertion_at_position(int C,int pos)
    {
        Node newNode=new Node();
        newNode.data=C;
        newNode.next=null;
        int itr=1;
        temp=head;
        while(itr<=pos)
        {
            prev=temp;
            temp=temp.next;
            itr++;
        }
        prev.next=newNode;
        newNode.next=temp;
    }
    public static void main(String [] args)
    {
        Scanner sc = new Scanner (System.in);
        SLL sll = new SLL();
        int size=sc.nextInt();
        for (int i=1;i<=size;i++)
        {
            int num=sc.nextInt();
            sll.insert(num);
        }
        int A=sc.nextInt();
        sll.insertion_at_starting(A);
        int B=sc.nextInt();
        sll.inserting_at_ending(B);
        int C=sc.nextInt();
        int pos=sc.nextInt();
        sll.insertion_at_position(C,pos);
        sll.display();
    }
}



