
Singleton เป็นรูปแบบของ Design Pattern มักจะใช้เพื่อให้มั่นใจได้ว่ามีเพียงอย่างเดียวของ object เพียงพอสำหรับงานที่ต้องการใช้งาน โดยส่วนใหญ่มักจะถูกใช้เมื่อมีความจำเป็นในการจำกัดการสร้าง object เพื่อประหยัดทรัพยากรหรือใช้งานแบบเดียวกันทั่วโปรแกรม

การใช้ Singleton นั้นมักจะประกอบด้วยขั้นตอนเหล่านี้

* การสร้าง Constructor ที่ Private นี้ทำให้ไม่สามารถสร้างออบเจกต์ของคลาสนี้จากภายนอกได้ และต้องการให้เข้าถึงได้เพียงแค่จากภายในคลาสเท่านั้น
* การสร้าง Static Method สำหรับการเข้าถึง Instance สร้างเมทอดที่สามารถเรียกใช้ได้จากภายนอกและสร้าง instance ของคลาส
* การเก็บ Instance เอาไว้ เพื่อให้สามารถเรียกใช้ instance นี้ได้ตลอดเวลาโดยไม่ต้องสร้างใหม่ทุกครั้ง

![image](https://github.com/YUKIEZ1182/Architecture/assets/128966973/c1cc6b2b-f8e2-4972-9154-61b00267c467)



`const Singleton = (function(){
    let pManager
  
    function ProcessManager() { /*...*/ }
  
    function createProcessManager()
    {
      pManager = new ProcessManager()
      return pManager
    }
  
    return {
        getProcessManager: () =>
        {
          if(!pManager)
            pManager = createProcessManager()
          return pManager
        }
    }
  })()
  
  const singleton = Singleton.getProcessManager()
  const singleton2 = Singleton.getProcessManager()
  
  console.log(singleton === singleton2)`
