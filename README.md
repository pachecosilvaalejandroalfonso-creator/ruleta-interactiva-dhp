import { useState } from "react";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";

export default function RuletaApp() {
  const secciones = [
    "Historia",
    "Música",
    "Deportes",
    "Cine",
    "Geografía",
    "Suma 1 punto",
    "Suma 2 puntos",
    "Resta 1 punto",
    "Resta 2 puntos",
    "Anula 1 turno",
    "Anula 2 turnos",
  ];

  const [jugadores, setJugadores] = useState([
    { nombre: "Jugador 1", puntos: 0 },
    { nombre: "Jugador 2", puntos: 0 },
    { nombre: "Jugador 3", puntos: 0 },
    { nombre: "Jugador 4", puntos: 0 },
    { nombre: "Jugador 5", puntos: 0 },
  ]);

  const [seleccion, setSeleccion] = useState(null);
  const [turno, setTurno] = useState(0);

  const girarRuleta = () => {
    const index = Math.floor(Math.random() * secciones.length);
    setSeleccion(secciones[index]);
  };

  const modificarPuntos = (correcta) => {
    setJugadores((prev) => {
      const nuevos = [...prev];
      let cambio = correcta ? 2 : -2;
      nuevos[turno].puntos = Math.min(16, Math.max(0, nuevos[turno].puntos + cambio));
      return nuevos;
    });
  };

  const siguienteTurno = () => {
    setTurno((prev) => (prev + 1) % jugadores.length);
  };

  return (
    <div className="p-6 grid gap-6">
      <h1 className="text-3xl font-bold text-center">Ruleta Interactiva</h1>

      <Card className="p-4 shadow-xl">
  <CardContent className="grid gap-4 text-center">
    <Button onClick={girarRuleta} className="text-lg p-4">Girar Ruleta</Button>

    {/* Ruleta Circular */}
    <div className="relative w-64 h-64 mx-auto rounded-full border-4 border-gray-400 overflow-hidden">
      {secciones.map((sec, i) => (
        <div
          key={i}
          className="absolute inset-0 flex items-center justify-center text-xs font-bold"
          style={{
            transform: `rotate(${(360 / secciones.length) * i}deg)`
          }}
        >
          <div
            className="absolute w-1/2 h-8 flex items-center justify-center bg-gray-200 border border-gray-400"
            style={{ transform: `rotate(${180 / secciones.length}deg)` }}
          >
            {sec}
          </div>
        </div>
      ))}
    </div>

    <div className="text-2xl font-bold">{seleccion || "---"}</div>
  </CardContent>
</Card>

      <Card className="p-4 shadow-xl">
        <CardContent className="grid gap-3">
          <h2 className="text-xl font-semibold text-center">Puntaje</h2>
          <table className="w-full text-center border">
            <thead>
              <tr className="bg-gray-200">
                <th className="p-2 border">Jugador</th>
                <th className="p-2 border">Puntos</th>
              </tr>
            </thead>
            <tbody>
              {jugadores.map((j, i) => (
                <tr key={i} className={turno === i ? "bg-yellow-100" : ""}>
                  <td className="p-2 border">{j.nombre}</td>
                  <td className="p-2 border">{j.puntos}</td>
                </tr>
              ))}
            </tbody>
          </table>
        </CardContent>
      </Card>

      <div className="grid grid-cols-2 gap-4">
        <Button onClick={() => modificarPuntos(true)} className="p-4 text-lg">Correcta</Button>
        <Button onClick={() => modificarPuntos(false)} className="p-4 text-lg">Incorrecta</Button>
      </div>

      <Button onClick={siguienteTurno} className="p-4 text-lg w-full">Siguiente turno</Button>
    </div>
  );
}
