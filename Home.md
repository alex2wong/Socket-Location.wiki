Welcome to the Socket-Location wiki!
标准输入输出流
int main(){
    //printf("pls input the value a:\n");
    fprintf(stdout, "pls input the value a:\n");
    int a;
    //scanf("%d",&a);
    fscanf(stdin,"%d",&a);
    if(a<0){
       fprintf(stderr, "the value must >0\n");
       return 1;
    }
}