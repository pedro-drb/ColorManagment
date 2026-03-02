# 🎨 Color Management — Conversões de Espaços de Cor

Aplicação desenvolvida em **C# (Windows Forms)** para estudo e visualização de conversões entre diferentes modelos de cor utilizados em computação gráfica e impressão.

O sistema permite ajustar valores interativamente e visualizar as conversões em tempo real entre:

* RGB
* CMYK
* HSV
* Escala de Cinza
* Hexadecimal

---

## 🚀 Funcionalidades

### 🔹 RGB → Conversões

A partir do modelo RGB é possível obter:

* ✅ RGB → CMYK
* ✅ RGB → HSV
* ✅ RGB → Escala de Cinza
* ✅ RGB → Hexadecimal
* ✅ Visualização da cor em tempo real

---

### 🔹 CMYK → RGB

* Conversão do modelo subtrativo para o modelo RGB
* Normalização de valores percentuais
* Visualização imediata da cor resultante

---

### 🔹 HSV → RGB

* Conversão baseada no modelo HSV
* Cálculo por setores do matiz (Hue)
* Atualização dinâmica da cor

---

## 🧠 Fundamentos das Conversões

### RGB

Modelo aditivo de cores:

```text
R, G, B ∈ [0,255]
```

---

### CMYK → RGB

Equações utilizadas:

```text
R = (1 − C)(1 − K)
G = (1 − M)(1 − K)
B = (1 − Y)(1 − K)
```

---

### RGB → HSV

Baseado em:

```text
V = MAX(R,G,B)
S = (MAX − MIN) / MAX
H depende do canal dominante
```

---

### HSV → RGB

Algoritmo por setores do matiz:

```text
h' = H / 60
i = floor(h')
f = h' − i
p = V(1−S)
q = V(1−Sf)
t = V(1−S(1−f))
```

---

### Escala de Cinza

Método de média simples:

```text
Gray = (R + G + B) / 3
```

---

### Hexadecimal

Conversão direta para o padrão web:

```text
#RRGGBB
```

---

## 🛠️ Tecnologias Utilizadas

* C#
* .NET Windows Forms
* Visual Studio
* Git e GitHub

---

## 📂 Estrutura do Projeto

```text
ColorManagment/
 ├── Form1.cs
 ├── Form1.Designer.cs
 ├── Program.cs
 └── ColorManagment.slnx
```

---

## ▶️ Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/ColorManagment.git
```

2. Abra o arquivo da solution:

```text
ColorManagment.slnx
```

3. Execute o projeto no Visual Studio (**F5**).

---

## 🎯 Objetivo

Este projeto tem como finalidade o estudo prático dos principais espaços de cor e suas transformações, permitindo compreender como diferentes representações de cor se relacionam em aplicações gráficas.

---

## 📸 Preview

<img width="499" height="506" alt="image" src="https://github.com/user-attachments/assets/9ea4d563-f62d-4814-afcf-aebec713f289" />
<img width="499" height="510" alt="image" src="https://github.com/user-attachments/assets/edf0844e-843e-4a88-922c-d332e91b9dc7" />
<img width="499" height="509" alt="image" src="https://github.com/user-attachments/assets/60d7150d-d2c9-4ca7-a0c3-6df70c516fd2" />

---

## 👨‍💻 Autor

**Pedro Baldi**

* GitHub: https://github.com/pedrobaldii01
* Curso: Ciência da Computação

---

## 📄 Licença

Projeto desenvolvido para fins educacionais.
