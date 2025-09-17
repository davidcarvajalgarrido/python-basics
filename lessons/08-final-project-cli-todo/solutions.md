# Lección 8 — Soluciones

## Ejercicio 1: Solución de referencia (una posible implementación)

```python
#!/usr/bin/env python3
"""
Gestor de tareas simple por línea de comandos
"""

import json
import argparse
from pathlib import Path
from datetime import datetime
from typing import List, Dict, Any

class TaskManager:
    def __init__(self, data_file: str = "tasks.json"):
        self.data_file = Path(data_file)
        self.tasks = self._load_tasks()
    
    def _load_tasks(self) -> List[Dict[str, Any]]:
        """Carga tareas desde archivo JSON"""
        if not self.data_file.exists():
            return []
        
        try:
            with self.data_file.open('r', encoding='utf-8') as f:
                return json.load(f)
        except (json.JSONDecodeError, IOError) as e:
            print(f"Error cargando tareas: {e}")
            return []
    
    def _save_tasks(self) -> bool:
        """Guarda tareas a archivo JSON"""
        try:
            with self.data_file.open('w', encoding='utf-8') as f:
                json.dump(self.tasks, f, indent=2, ensure_ascii=False)
            return True
        except IOError as e:
            print(f"Error guardando tareas: {e}")
            return False
    
    def add_task(self, description: str) -> bool:
        """Añade una nueva tarea"""
        if not description.strip():
            print("La descripción no puede estar vacía")
            return False
        
        # Generar ID único
        next_id = max([task.get('id', 0) for task in self.tasks], default=0) + 1
        
        new_task = {
            'id': next_id,
            'description': description.strip(),
            'completed': False,
            'created': datetime.now().isoformat()
        }
        
        self.tasks.append(new_task)
        self._save_tasks()
        print(f"Tarea añadida: {description}")
        return True
    
    def list_tasks(self, show_completed: bool = True) -> None:
        """Lista todas las tareas"""
        if not self.tasks:
            print("No hay tareas")
            return
        
        filtered_tasks = self.tasks
        if not show_completed:
            filtered_tasks = [t for t in self.tasks if not t['completed']]
        
        if not filtered_tasks:
            print("No hay tareas que mostrar")
            return
        
        for task in filtered_tasks:
            status = "✓" if task['completed'] else "○"
            print(f"{status} [{task['id']}] {task['description']}")
    
    def complete_task(self, task_id: int) -> bool:
        """Marca una tarea como completada"""
        task = self._find_task(task_id)
        if not task:
            print(f"Tarea {task_id} no encontrada")
            return False
        
        if task['completed']:
            print(f"La tarea {task_id} ya está completada")
            return False
        
        task['completed'] = True
        task['completed_at'] = datetime.now().isoformat()
        self._save_tasks()
        print(f"Tarea {task_id} completada: {task['description']}")
        return True
    
    def remove_task(self, task_id: int) -> bool:
        """Elimina una tarea"""
        task = self._find_task(task_id)
        if not task:
            print(f"Tarea {task_id} no encontrada")
            return False
        
        self.tasks.remove(task)
        self._save_tasks()
        print(f"Tarea {task_id} eliminada: {task['description']}")
        return True
    
    def _find_task(self, task_id: int) -> Dict[str, Any]:
        """Encuentra una tarea por ID"""
        for task in self.tasks:
            if task['id'] == task_id:
                return task
        return None

def main():
    parser = argparse.ArgumentParser(description='Gestor de tareas simple')
    parser.add_argument('--file', default='tasks.json', 
                      help='Archivo de datos (default: tasks.json)')
    
    subparsers = parser.add_subparsers(dest='command', help='Comandos disponibles')
    
    # Comando add
    add_parser = subparsers.add_parser('add', help='Añadir nueva tarea')
    add_parser.add_argument('description', nargs='+', help='Descripción de la tarea')
    
    # Comando list
    list_parser = subparsers.add_parser('list', help='Listar tareas')
    list_parser.add_argument('--pending', action='store_true', 
                           help='Solo tareas pendientes')
    
    # Comando done
    done_parser = subparsers.add_parser('done', help='Marcar tarea como completada')
    done_parser.add_argument('id', type=int, help='ID de la tarea')
    
    # Comando remove
    remove_parser = subparsers.add_parser('remove', help='Eliminar tarea')
    remove_parser.add_argument('id', type=int, help='ID de la tarea')
    
    args = parser.parse_args()
    
    if not args.command:
        parser.print_help()
        return
    
    manager = TaskManager(args.file)
    
    if args.command == 'add':
        description = ' '.join(args.description)
        manager.add_task(description)
    
    elif args.command == 'list':
        show_completed = not args.pending
        manager.list_tasks(show_completed)
    
    elif args.command == 'done':
        manager.complete_task(args.id)
    
    elif args.command == 'remove':
        manager.remove_task(args.id)

if __name__ == '__main__':
    main()
```
