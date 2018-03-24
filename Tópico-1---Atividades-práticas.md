# Atividades Individuais
## 1
```
FileInputStream fis = new FileInputStream(args[0]);
DataInputStream dis = new DataInputStream(fis);

int valor = dis.readInt();
dis.close();
System.out.println(Integer.toHexString(valor));
```
**Em um arquivo `.class` o retorno dos 4 primeiros bytes sempre será `CAFEBABE`**

## 2
```
DataInputStream ins = new DataInputStream(new BufferedInputStream(new FileInputStream(args[0])));
try {
    int value = ins.readInt();
    if (value == 0xffd8ffe0) {
        System.out.println("É um jpeg.");
    } else {
        System.out.println("Não é um jpeg.");
    }
} finally {
    ins.close();
}
```

## 3
```
Path arquivo = Paths.get(args[0]);
Charset utf8 = Charset.forName("UTF-8");
BufferedReader br = Files.newBufferedReader(arquivo, utf8);

String linha;
while ((linha = br.readLine()) != null) {
    System.out.println(linha);
}
```

## 4
```
PrintWriter pw = new PrintWriter(args[0], "UTF-8");
pw.write(args[1]);
pw.close();
```