
#include <iostream>

using namespace std;
// Nama = riki muhammad ikbal
// NIM = 1121031006
// Kleas = B

int main()
{
    int HH,MM,SS,a,b;
    b=a=0;
    while(b==0)
    {
        cout<<"set jam : "<<endl;
        cin>>HH;
        cout<<"set menit : "<<endl;
        cin>>MM;
        cout<<"set detik : "<<endl;
        cin>>SS;
        if(HH<23&&MM<59&&SS<59)
            b++;
        else
            system("cls");
    }
    while(a==0)
    {
        system("cls");
        cout<<HH<<":"<<MM<<":"<<SS<<endl;
        SS++;
        if(SS>59)
        {
            SS=0;
            MM++;
        }
        if(MM>59)
        {
            MM=0;
            HH++;
        }
        if(HH>23)
        {
            HH=0;
        }
    }
    return 0;
}
